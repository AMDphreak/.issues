---
title: Start recovers when a shell call hangs or times out
repository: gelenmedya/rustyfiles
pull_number: 7454
url: https://github.com/gelenmedya/rustyfiles/pull/7454
submitted: 2026-12-28
status: submitted
media: none
---

## Summary
Hi! When a single shell call hangs on `rf-shell-sta`, Start menu app search and the Recommended panel stall behind repeated 20-second timeouts (`quick search: All apps not read after 20005 ms: the shell did not list the apps in 20s`).

On my PC running 1.3.5, `%APPDATA%\rustyfiles\rustyfiles.log` recorded 16 consecutive 20-second timeouts from `20:48:59Z` to `20:54:20Z`. During that window, Start menu search returned only folders (no apps) and the Recommended panel under Pinned disappeared.

Three issues combined to keep the Dock wedged:

1. `crates/rf-win/src/sta.rs` kept a single `OnceLock<ShellThread>` (`rf-shell-sta`) with no stuck-thread recovery, unlike `MENU_THREADS` (`MENU_STUCK_AFTER`, #2713).
2. Plain `sta::call` and `sta::call_first` did not cancel queued jobs when the caller timed out (unlike `from_start`), so timed-out `apps::list()` calls piled up on the shell thread and ran sequentially for nobody.
3. `crates/rf-app/src/quick_search.rs` blocked synchronously on `refresh_apps_now()` in `apps()` whenever `APPS_DIRTY` was set, even when a cached list was already available.

This PR addresses all three:

- Replaces `THREAD: OnceLock<ShellThread>` with `SHELL_THREADS` using the existing `is_stuck` pattern (`SHELL_STUCK_AFTER = 20s`, capped at `MAX_SHELL_THREADS = 6`, started asynchronously via `start_async` so spawning never blocks the caller on OLE/COM setup). `drain()` checks `SHELL_THREADS` before `MENU_THREADS`.
- Adds `given_up` cancellation via `call_on` in `sta::call` and `sta::call_first`, matching `from_start`, so timed-out jobs that have not started yet are skipped when popped.
- In `quick_search::apps()`, serves the cached `fallback` list immediately when `APPS_DIRTY` is true while running a single coalesced background refresh (`DIRTY_REFRESHING` with a `Drop` reset guard) and notifying listeners if the list changed.

Related to #4860 and #3488.

## How it was tested
- Windows 11 (local dev build via `scripts\cargo-guard.cmd`):
  - `scripts\cargo-guard.cmd test -p rf-win sta::tests` — 13 passed, 0 failed (including 2 new tests covering queued-call cancellation on timeout and stuck-thread replacement capped at `MAX_SHELL_THREADS`).
  - `scripts\cargo-guard.cmd test -p rf-app quick_search` — 50 passed, 0 failed (including 1 new test covering coalesced single-flight background refresh and panic-safe flag reset).

## Not tested
- Not reproduced with a synthetic hung COM shell extension inside a live Dock window.
- Not tested on Windows 10 or ARM64.

## Update notes
Start search and Recommended stay responsive and recover automatically if a Windows shell call hangs or times out.
