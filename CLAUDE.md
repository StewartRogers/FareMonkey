# CLAUDE.md

FareMonkey watches flight prices with SerpAPI's Google Flights API, sends Telegram alerts when a fare moves past a threshold, and charts the price history in a Flask dashboard. It runs from cron on a Raspberry Pi. `README.md` is the user-facing documentation; this file covers what you need to know to change the code safely.

## Commands

```bash
./setup.sh                                   # create/upgrade .venv, seed .env and routes.json (idempotent)
.venv/bin/python -m pytest tests/            # run the tests (no API calls, crontab mocked)
.venv/bin/python -m pip_audit                # check installed packages for known advisories
./startweb.sh                                # dashboard at http://localhost:5000 (PORT=… to change)
.venv/bin/python flight_monitor.py --trim    # prune old data; costs no searches
```

**Ask before running the monitor itself.** `flight_monitor.py --force`, `--scan [--days N]`, and a plain run at a scheduled time all spend real searches from a 250-per-month plan. A plain run at an unscheduled minute does nothing, by design.

## Layout

- `flight_monitor.py`: the monitor and cron entry point. It loads `routes.json`, searches SerpAPI, compares prices against `state.json`, sends alerts and records history. Flags: `--force`, `--scan`, `--trim`.
- `app.py`: the Flask dashboard, the route editor (`/routes`, writes `routes.json`) and the schedule page (`/schedule`, writes this machine's crontab). It imports `state_lock`, `route_label`, `route_search_cost` and `_is_legs_route` from `flight_monitor.py`. Reuse those; don't duplicate them.
- `templates/`: Jinja templates. Chart.js comes from a CDN; there's no frontend build step.
- `tests/`: `test_flight_monitor.py` and `test_app.py`.
- Local only, gitignored, never commit: `routes.json`, `state.json`, `state.json.lock`, `responses.jsonl`, `flight_monitor.log`, `.env`, `.venv/`. `routes.example.json` is the tracked template.

## Python, dependencies, config

- Supports Python 3.10–3.13. `tests.yml` runs the full matrix; the Pi runs 3.13. Write to the 3.10 subset: no `datetime.UTC`, `tomllib`, `except*`, or stdlib modules removed in 3.12/3.13. On 3.10, `datetime.fromisoformat()` only parses `isoformat()` output.
- Always call `.venv/bin/python` and `.venv/bin/pip` by path. Never use `pip install --user` or `--break-system-packages`: Debian marks the system Python externally managed (PEP 668).
- `requirements.txt` uses open ranges, not pins, so each interpreter in the range resolves to versions it can run. Keep the security floors. `certifi`, `urllib3` and `werkzeug` are transitive dependencies listed only for their floors. `pytest` and `pip-audit` are dev tools and stay out of the file.
- Chart.js is pinned with a Subresource Integrity hash in `templates/dashboard.html`. When bumping it, recompute the hash with `openssl dgst -sha256 -binary chart.umd.min.js | base64` and check it against jsDelivr's.
- All configuration comes from environment variables, read with `os.environ.get()` and a default. `python-dotenv` loads `.env` if it's present. When adding a variable, document it in both `README.md` and `.env.example`.
- GitHub Actions are pinned to commit SHAs; Dependabot keeps the pins current.

## Search budget (the most important constraint)

The user's SerpAPI plan allows 250 searches a month. `MONTHLY_CALL_CAP` defaults to 240. Don't raise that default, and don't add a search path that bypasses the cap.

- Call `can_make_calls()` before any search, and `record_call()` once per real search. The cap is checked against SerpAPI's own `this_month_usage`, which `sync_account_quota()` fetches at startup from the free `account.json` endpoint. The local `state.json` → `api_calls` counter only feeds the dashboard's chart. If the sync fails, `can_make_calls()` refuses every search. Keep it failing closed.
- For any cost estimate or counter, use `route_search_cost(route)`. An N-leg route costs N searches.
- The usage sync runs before `state_lock()` is taken. If acquiring the lock had to wait for another process, `resync_usage_if_waited()` syncs again. Keep that when changing `main()` or `run_scan()`.
- Never schedule hourly runs. The default schedule is `30 7,13,19 * * *`, inside the default active hours (7–22).
- `.github/workflows/monitor.yml` is a manual-only smoke test. It passes no Telegram credentials and commits nothing. Don't add a schedule to it.

## Behaviour you can't infer from the code alone

- **Scheduling.** Each route's `run_times` (`"HH:MM"`) is the single source of truth. The crontab is the union of every route's times: `schedule_plan()` in `app.py` computes it, and `POST /api/schedule` installs it. On each firing, `route_runs_at()` keeps the routes due within `RUN_TIME_TOLERANCE_MIN`. A route with no `run_times` runs at every firing. The older `run_hours` field is deprecated but still honoured. Outside active hours the monitor exits without searching; that's intentional.
- **Multi-leg routes** (a `legs` array of 2 or more legs) are priced as the sum of independent one-way searches. Don't switch to SerpAPI's multi-city mode (`type=3`): it prices only the first leg per request. That mistake once shipped and understated fares.
- **Stops.** Itineraries with 2 or more stops are dropped client-side, because SerpAPI's `stops` parameter only distinguishes nonstop from any number of stops. `EXCLUDE_US_CONNECTIONS` additionally drops US layovers, using `US_HUBS`.
- **Teens** pay adult fares, so they're added to `adults` in the SerpAPI request. The separate `teens` count is used only to label alerts. **`max_duration_hours`** is converted to minutes for SerpAPI's `max_duration`.
- **Route labels.** `route_label()` produces the `state.json` key: `"ORIGIN-DEST DATE"`, or the airport chain for multi-leg routes (`"JFK-HEL-BER-JFK 2026-09-15"`). The label leaves out return date, class and passenger counts, so `load_routes()` and `validate_routes()` reject routes with duplicate labels.
- **`previous_price`** is stored with each price rather than derived from `history`, so the dashboard shows the same change the alert reported, even after old history is trimmed.

## State and concurrency

- `state.json` is the only mutable data store and must stay human-readable JSON. Its top-level keys are `prices` (per label: `price`, `previous_price`, `updated`, `details`, `history`), `api_calls`, `account_usage`, `last_run` and `flex_scans`. Multi-leg routes keep their per-leg breakdown in `details.legs`.
- Write it atomically (temp file + `os.replace`, as `save_json()` does). Wrap every read-modify-write in `flight_monitor.state_lock()` (an `fcntl.flock` on `state.json.lock`) for the whole operation, not just the save. The monitor and the dashboard are separate processes.
- The dashboard never writes price data. Its only `state.json` write is `DELETE /api/routes/<label>`.

## Security

- The dashboard has no authentication and binds to `0.0.0.0` (`127.0.0.1` when `FLASK_DEBUG` is on). Every endpoint must stay behind `_reject_foreign_requests()`, which allowlists `Host` headers against DNS rebinding and requires same-origin POST and DELETE requests against CSRF. Keep `_security_headers()`. Never use `request.get_json(force=True)`.
- `POST /api/schedule` requires a JSON content type and refuses schedules that are over the cap or outside active hours. `read_crontab()` returns `None` when the crontab can't be read, and publishing must refuse in that case so the user's other cron jobs aren't wiped.
- `build_cron_block()` writes `sys.executable` into the crontab, so the dashboard must run under the venv interpreter (`startweb.sh`).
- Every log line passes through `_redact()`, because `requests` puts the full URL, including the API key, into exception messages. Create private files with `_open_private()` (mode 0600).

## Tests

- Tests must make no network calls and must not touch the real crontab. An autouse fixture in `test_app.py` stubs `read_crontab()`; mock `subprocess.run` on any path that would run `crontab`.
- When you change logic, add or update tests in the matching file.

## Docs

When behaviour, environment variables or files change, update `README.md` (and `.env.example` for variables) in the same change.
