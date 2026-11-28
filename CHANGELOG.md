# Changelog

All notable changes. Versions follow [semver](https://semver.org); tags are `vX.Y.Z`.

## Unreleased

- `/reaper` status: separate `watching:` (live, this session) from `recent:` (log history), say `none` when empty, and color actions by severity.

## 0.1.1 - 2026-11-10

- Fix: on Linux, orphans re-parented to a subreaper (`systemd --user`, CI runners) instead of PID 1 were never seen.

## 0.1.0 - 2026-11-10

- Sweep detached processes and `omp.session`-labelled containers every minute.
- Close abandoned headless browsers and kinds you marked "close"; record the rest for `/reaper review`.
- Ask the owning agent about its own leftovers via `reaper_hold`; notify you after `maxAsks` unanswered asks.
- Settings via `omp plugin config`: `dryRun`, `graceMinutes`, `maxAsks`, `closeHeadlessBrowsers`.
