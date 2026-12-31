---
title: Reduce idle Dock CPU, kernel time, and thread churn
repository: gelenmedya/rustyfiles
pull_number: 8500
url: https://github.com/gelenmedya/rustyfiles/pull/8500
submitted: 2026-12-31
status: submitted
media: none
---

## Summary

Hi! On Windows 11 with a few hundred background processes, `rustyfiles.exe --dock` was burning ~15–24% of a CPU core (mostly in kernel time) while sitting idle. Profiling showed the main culprit was repeated `CreateToolhelp32Snapshot` calls during taskbar refreshes (`155–285 ms` of kernel time each on ~555 processes), alongside a few extra threads and wakeups in `rf-glass`, WinEvent hooks, and multi-monitor desktop cover mode.

This PR keeps the fix small and focused:

- Replace `CreateToolhelp32Snapshot` in `dock::identity::process_names()` with `EnumProcesses` (`~0.3 ms`) plus a PID-to-basename cache that queries image names only for newly seen PIDs, prunes exited PIDs, and resets every 60 s to guard against rapid PID reuse.
- Reuse that cached list in `dock::remote_session::snapshot_processes()`, calling `ProcessIdToSessionId` and `NtQueryInformationProcess(ProcessBasicInformation)` only for matching remote-host executables (protects Windows 10 and Desktop Duplication fallback sessions from the same snapshot cost every 2 s).
- Reuse a single lazily-started `rf-glass-access` worker thread (with one WinRT MTA apartment) instead of spawning a new OS thread every 10 s, and release it if capture permission is withdrawn.
- Use `rest::BEHIND_QUIET_WAIT_MS` (100 ms, matching `crossproc::SCAN_EVERY`) instead of `QUIET_WAIT_MS` (50 ms) in `Engine::frame_wait_unheld_ms` when `CaptureMode::Session` has no glass window in front, halving idle/behind wakeups.
- Add `WINEVENT_SKIPOWNPROCESS` to `dock::toastpos` and via `tasklist::watch_other_processes` for `dock::task_feed` (leaving `tasklist::watch` unchanged for callers like `bar-preview`), and short-circuit `toastpos::is_shell_overlay` on `WS_EX_TOPMOST` with a zero-allocation UTF-16 class comparison.
- Share one foreground `ImageCache` (`ThumbPool`) across all desktop cover monitors in `CoverHost` instead of spawning 5 normal-priority `rf-thumb-*` threads per display.

Tradeoffs / scope notes:
- This does not change `crossproc::SCAN_EVERY` (100 ms `EnumWindows` scan, ~2–3% CPU on `rf-glass` even at 1 fps) or `rest::BEHIND_FPS` (20 fps, ~0.6–1.25% 3D GPU), so those remain noted in `#8499` for a separate look without risking visual or cross-process feedback regressions here.
- `process_names()` caches empty names for inaccessible/system PIDs until the 60 s reset or PID exit so protected processes aren't retried on every taskbar event.

Happy to adjust anything that doesn’t fit the project’s taste.

Addresses #8499

## Before / After (clean `main` `1c5cae044`, Windows 11 26300, Ryzen 7 5700G, RX 6600 XT, ~555 processes)

Measured with isolated `--dock` runs (`RUSTYFILES_CONFIG_DIR` + `RUSTYFILES_DESKTOP_DIR`, `shell_hide_taskbar`/`shell_tray_host`/`shell_win_key`/`shell_own_switcher`/`dock_reserve`/`dock_all_monitors` = `false`, `RUSTYFILES_GLASS_STATS=1`):

| Config | Metric | Before (`main`) | After | Change |
|---|---|---:|---:|---:|
| `cover-glass` | Total CPU (% 1 core) | 18.43% | 8.85% | −52% |
| `cover-glass` | Kernel CPU (% 1 core) | 17.65% | 6.97% | −61% |
| `cover-glass` | `TppWorkerThread` | 13.74% | 1.36% | −90% |
| `cover-glass` | `rf-thumb-*` threads | 10 (2 pools) | 5 (1 pool) | −50% |
| `cover-glass` | Total threads | 122 | 116 | −6 |
| `nocover-glass` | Total CPU (% 1 core) | 16.86% | 9.06% | −46% |
| `nocover-glass` | Kernel CPU (% 1 core) | 15.46% | 6.97% | −55% |
| `nocover-glass` | `TppWorkerThread` | 12.65% | 1.77% | −86% |
| `nocover-glass` | Total threads | 104 | 97 | −7 |
| `cover-glass` (`BG_FPS=1`) | `rf-glass` idle turns/s | 18 turns/s | 10 turns/s | −44% |
| `cover-glass` (`BG_FPS=1`) | 3D GPU | — (0.10% nocover) | 0.11% | — |
| `rf-glass-access` | Thread spawns | 1 new thread / 10 s | 1 persistent thread | — |

## Verification

- `cargo test --profile fast -p rf-glass --lib -- the_permission_check_is_not_made_on_the_engine_thread` → 1 passed (verifies off-thread execution, reuse of the same worker `ThreadId` across checks, and teardown on `Access::Not`).
- `cargo test --profile fast -p rf-win --lib -- dock::identity::tests dock::remote_session::tests dock::toastpos::tests` → 22 passed, 1 ignored (includes new unit tests for `refresh_proc_names` caching/pruning/TTL, `parent_pid_of` + `is_remote_host_exe`, and `is_core_window_utf16`).
- `cargo build --profile fast -p rf-app --bin rustyfiles` → succeeded.
- Verified zero UI/behavioral regressions in `dock` glass mode and multi-monitor cover startup during live profiling.
