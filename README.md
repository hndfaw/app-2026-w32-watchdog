# Watchdog

> Watches your local scheduled jobs (launchd/cron), explains **why** a run failed — not just that it did — and retries the recoverable ones.

Declare each job (log path, expected firing window, success markers), then run
`watchdog check` every morning: it parses the night's logs, classifies every failure
(`never-fired`, `no-network`, `auth-expired`, `silent-no-op`, `nonzero-exit`,
`quota-stalled`), notifies you, and re-runs the recoverable ones.

Built one PR per evening by [weekly-lab](https://github.com/topics/weekly-lab) — week 2026-W32.
See `SPEC.md` for the scope and `TICKETS.md` for the plan.
