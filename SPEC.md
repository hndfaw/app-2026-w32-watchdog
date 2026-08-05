# Watchdog

> Watches your local scheduled jobs (launchd/cron), explains **why** a run failed — not just that it did — and retries the recoverable ones.

- **Week:** 2026-W32   **Created:** 2026-08-05
- **Repo:** app-2026-w32-watchdog

## Problem
Local automations fail silently. A launchd job fires during a dark wake with no DNS, an
OAuth token quietly expires, a script runs but produces nothing — and the log just stops.
Nobody notices until days later, and then the debugging starts from zero: *did it fire?
did it have network? did auth work?* Watchdog reads the logs your jobs already write and
answers that question every morning. (Motivating incident: weekly-lab's own cron fired all
6 times one night and produced 0 PRs — DNS was down during a macOS dark wake — and nothing
surfaced it until the next morning.)

## Target user
Anyone running local scheduled automations on a Mac: launchd agents, cron jobs, nightly
build/scrape/backup scripts. First user: weekly-lab itself.

## MVP features (the week's roadmap)
- [ ] **Job config** — declare each watched job: name, log path, expected firing window,
      success/failure markers, and (optionally) how to retry it
- [ ] **Log ingestion + run detection** — parse a job's log into discrete runs with
      timestamps and outcomes
- [ ] **Failure classification** — the core: label each bad night with a cause —
      `never-fired` (machine asleep / agent unloaded), `no-network`, `auth-expired`,
      `silent-no-op` (ran, produced nothing), `nonzero-exit`, `quota-stalled`
- [ ] **Morning digest** — one `watchdog check` run produces a per-job verdict and a
      readable digest (terminal + markdown file + macOS notification on failures)
- [ ] **Auto-retry** — opt-in per job: recoverable classes (e.g. `no-network`) get the
      job's retry command re-run once, with the result folded into the digest

## Stretch (only if time)
- Optional LLM-written digest prose via local `claude -p` when available (template
  fallback; the model call is **mocked in tests** and never required)
- `watchdog install` — print/install a launchd plist that runs the morning check itself
- History view: `watchdog history <job>` showing the last N nights as a sparkline table

## Tech stack
- **Node.js + TypeScript CLI** (commander) — the job is file parsing and classification;
  a CLI that launchd can run is the honest shape, same toolchain the lab already uses.
- **Vitest** — classifiers and parsers are pure functions over fixture logs; ideal unit
  tests, no mocking of the world needed.
- **Zero keys, zero services** — reads local files, writes local files, notifies via
  `osascript`. Degrades to plain-template digests without any LLM.

## Non-goals
- Not a daemon: no long-running process; one-shot runs scheduled by launchd/cron itself.
- Not a general observability platform: no metrics, no server, no web UI this week.
- Not cross-platform this week: macOS first (launchd, osascript); Linux cron is stretch.
- No editing or managing the watched jobs themselves — watch, explain, retry only.

## Definition of done (for the week)
All MVP boxes checked; pointing Watchdog at weeklylab's own `logs/` with a 4-job config
correctly classifies the real 2026-07 incident nights (`never-fired` and `no-network`)
from fixture copies of those logs, and `watchdog check` gives a correct morning digest a
new user can set up in under 10 minutes from the README.

Plus the standing lab bar (every weekly app, non-negotiable):
- [ ] Deployed at a public URL (or installable release) that actually responds
- [ ] CI green: tests + build run on every PR
- [ ] README explains how to run, deploy, and use it; LICENSE present
- [ ] Machine cleanup: dev servers killed, test-only installs removed, no stray
      processes/ports/tabs, merged ticket branches pruned
