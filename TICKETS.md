# Tickets — Watchdog

- **Deadline:** 2026-08-12
- **Total:** 14
- **Cadence:** one PR per build firing, hourly 6–11 PM ET,
  quota = ceil((remaining + opened_today) / days_left) — start-of-day remaining

Ordered so the repo stays runnable throughout: scaffolding first, pure logic next,
CLI surfaces on top, deploy + done-pass last.

| # | Ticket | Status | PR | Date |
|---|--------|--------|----|------|
| 1 | Scaffold Node + TypeScript CLI (commander) with build + npm scripts | todo | | |
| 2 | Add Vitest setup, test script, and a smoke test | todo | | |
| 3 | Job config schema + loader: name, log path, firing window, markers, retry command + validation + tests | todo | | |
| 4 | Log ingestion: parse a job log into discrete runs (timestamp, duration, raw outcome) + fixture logs + tests | todo | | |
| 5 | Classifiers I: never-fired (empty window) and silent-no-op (ran, no success marker) + tests | todo | | |
| 6 | Classifiers II: no-network, auth-expired, nonzero-exit, quota-stalled + tests | todo | | |
| 7 | `watchdog check`: run all classifiers, per-job verdict table in terminal, non-zero exit on failures | todo | | |
| 8 | Digest generator: markdown morning digest across jobs (per-job cause + one-line fix hint) + tests | todo | | |
| 9 | macOS notification on failure (osascript) + `--digest-file` output for launchd runs | todo | | |
| 10 | Auto-retry: opt-in per job for recoverable classes, single attempt, result folded into digest + tests | todo | | |
| 11 | `watchdog init`: interactive starter config + bundled sample config with fixture logs that reproduce the 2026-07 weekly-lab incident | todo | | |
| 12 | Polish pass: `--help` texts, colored output, error messages, config edge cases | todo | | |
| 13 | Deploy + CI: ci.yml (vitest + build on PR), release.yml packing a GitHub Release (v0.1.0, `npm pack` tarball + install instructions), README install section | todo | | |
| 14 | Definition-of-done pass: LICENSE, README final, release artifact verified installable, machine cleanup, mark Done | todo | | |

## Specs for tickets 13–14 (so any Builder session implements exactly this)

**Ticket 13 — deploy + CI:**
- `.github/workflows/ci.yml`: `on: pull_request` → checkout@v4, setup-node@v4 (node 22,
  `cache: npm`), `npm ci`, `npm test`, `npm run build`.
- `.github/workflows/release.yml`: `on: push` of tag `v*` → build, `npm pack`, create a
  GitHub Release with the tarball attached (`gh release create` or softprops action).
- Tag and push `v0.1.0` once green. Install artifact:
  `npm install -g https://github.com/hndfaw/app-2026-w32-watchdog/releases/download/v0.1.0/<tarball>`
  — verify the URL responds and a global install exposes `watchdog --help`.
- **Cleanup in the same session:** `npm uninstall -g` the test install immediately after
  verifying (the user's top-priority rule — nothing stays installed).

**Ticket 14 — definition-of-done pass (must be the last ticket):**
- README: what it does, quickstart (`watchdog init` → `watchdog check`), config reference,
  launchd scheduling example, release install instructions.
- MIT `LICENSE` (copyright 2026 Hindreen Abdullah).
- Verify `curl -sIL https://github.com/hndfaw/app-2026-w32-watchdog/releases/latest | head -1`
  resolves and the latest CI + release runs are green.
- **Machine cleanup — non-negotiable before Done:** no global npm installs left
  (`npm ls -g` clean of watchdog), no stray node processes, `git fetch --prune`, delete
  merged `ticket/*` branches locally and on origin.
- Only then set `PROGRESS.md` status to `Done` and flip `"status": "done"` in
  `~/code/weeklylab/state.json`.
