# Watchdog

> Watches your local scheduled jobs (launchd/cron), explains **why** a run failed — not just that it did — and retries the recoverable ones.

Local automations fail silently: a job fires during a dark wake with no DNS, an OAuth
token quietly expires, a script runs but produces nothing — and the log just stops.
Watchdog reads the logs your jobs already write and answers the morning question
*"did it fire? did it have network? did auth work?"* — classifying each bad night as
`never-fired`, `no-network`, `auth-expired`, `silent-no-op`, `nonzero-exit`, or
`quota-stalled`, notifying you, and re-running the recoverable ones.

**Status:** planned — this repo holds the spec and ticket plan; implementation has not
started. See `SPEC.md` for the full scope and `TICKETS.md` for the build plan.

## Planned shape

- **Node.js + TypeScript CLI** — a one-shot `watchdog check` that launchd/cron can run;
  no daemon, no server, no accounts, no API keys
- **Job config** — declare each watched job: name, log path, expected firing window,
  success/failure markers, and optionally a retry command
- **Morning digest** — per-job verdict with cause and a one-line fix hint, in the
  terminal, a markdown file, and a macOS notification on failures
