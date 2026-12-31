---
title: Dock burns 15-24% CPU (mostly kernel time) while idle due to repeated CreateToolhelp32Snapshot calls and extra thread churn
repository: gelenmedya/rustyfiles
issue_number: 8499
url: https://github.com/gelenmedya/rustyfiles/issues/8499
submitted: 2026-12-31
status: submitted
media: none
---

While running `rustyfiles.exe --dock` on Windows 11, the dock process burns roughly 15–24% of one CPU core (almost all of it in kernel time), ~1% continuous 3D GPU, ~120 threads, and 2,500–3,200 handles even when idle. I profiled both my installed v1.3.5 dock and a clean `main` (`1c5cae044`) build and traced the bulk of the idle kernel CPU to repeated `CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0)` calls inside `rf_win::dock::identity::process_names()`, along with several smaller thread/wakeup inefficiencies in `rf-glass`, WinEvent hooks, and multi-monitor desktop cover mode.

### Environment

- **OS:** Windows 11 Pro Build 26300 (x86_64)
- **Hardware:** AMD Ryzen 7 5700G (8C/16T), AMD Radeon RX 6600 XT (LUID `0xa094c054`), 63.8 GB RAM, dual monitors
- **Running processes:** ~555
- **Versions tested:**
  - Installed `v1.3.5` (long-running live dock PID `193524`, started ~60 h earlier)
  - Clean local `fast`-profile build of `main` (`1c5cae044`, which already includes `#8312`, `#8329`, and `next_tick_mirrors()`)

### Related issues checked

- `#8303` (closed; fixed on `main` via `#8312`/`#8329`): IME 0 ms spin on elevated windows and auto-hidden dock polling. Still reproduces here on `main` with `dock_autohide = false` and non-elevated foreground apps.
- `#7649` (open): High idle CPU in shell mode on Win10 22H2 (no root cause yet — likely hit by the same `CreateToolhelp32Snapshot` paths, especially `remote_session.rs` on Win10 where `CaptureMode::Affinity` is used).
- `#4157` (open): `EtwRegistration` handle leak from Intel Optane shell extension. Different from the handle breakdown below.
- `#8479` (open): Cursor stutter moving across the system tray on RX 7900 XTX.
- `#7645` (open): AppHang after AMD GPU TDR (`0x887A0006`).

### Live v1.3.5 telemetry (`PID 193524`, ~60 h uptime)

- **CPU:** 14.8%–24.2% of 1 core (**14.1%–24.2% kernel**); accumulated **23,508.8 CPU-s** (~6.5 CPU-hours)
- **3D GPU:** 0.53%–2.0% continuous (RX 6600 XT)
- **Handles:** 3,140–3,226 (main file manager process: 2,273–2,368)
  - Breakdown of 3,149 handles: `1,765 Event`, `379 Key`, `344 Type56` (likely `EtwRegistration`), `162 Section`, `72 Semaphore`, `70 Thread`, `62 File`, `59 IoCompletion`, `48 Mutant`, `47 DxgkSharedResource`, `44 WaitCompletionPacket`, `30 ALPC Port`, `18 DxgkCompositionObject`, `16 DxgkSharedSyncObject`, `15 IRTimer`, `7 TpWorkerFactory`
- **Threads:** 119–123 (`72–73` Rust threads, `32` `amdxx64.dll` threads, `6` `TppWorkerThread`)
- **I/O:** 75 IO Other ops/s, 3.6 IO Read ops/s, 78.5 page faults/s
- **Memory:** 162–174 MB WS / 358 MB private

Notable living thread totals (of ~8,500 s living; ~14,400 s burned by exited `TppWorkerThread` workers):

| Thread | Total CPU | Kernel | % Kernel |
|---|---:|---:|---:|
| `TppWorkerThread` (live bursts) | 9.4%–18.8% core | ~97–100% | ~100% |
| `rf-glass` | 5,424.6 s | 4,605.1 s | 85% |
| `main` | 866.1 s | 483.5 s | 56% |
| `taskbar-hide` | 638.6 s | 558.3 s | 87% |
| `rf-dock-toasts` | 240.4 s | 234.6 s | 97.6% |
| `rf-tray-host` | 226.4 s | 205.3 s | 90.7% |
| `rf-taskwatch` + `rf-taskwatch-coalesce` | 203.8 s + 60.1 s | 197.6 s + 53.5 s | 97% / 89% |
| `rf-zoomwatch` | 159.4 s | 151.5 s | 95% |
| `desktop-peek` | 102.3 s | 99.6 s | 97.4% |
| `rf-dock-system` | 91.2 s | 81.7 s | 90% |
| `12 × notify-rs windows loop` | 172.2 s | 119.2 s | 69% |
| `2 × rf-thumb-{0..3,quick}` (10 threads) | — | — | — |

Also observed in `rustyfiles.log` on v1.3.5:
- `2026-12-28T20:49:24Z`: GPU device lost (`0x887A0005`), fell back to Desktop Duplication (`0x80070057`), then later returned to WGC (`GraphicsCapture.dll` started `2026-12-30T22:28:20` local).
- `2026-12-31T04:28:20Z` (exact same second): `ERROR gpui::window ... RefCell already borrowed: attempted mutable App borrow at window.rs:2023:22; existing mutable borrow group began at crates\rf-app\src\lib.rs:2419:20`.

### Clean `main` (`1c5cae044`) reproduction

Isolated `--dock` runs using a separate `RUSTYFILES_CONFIG_DIR` and `RUSTYFILES_DESKTOP_DIR` (with `shell_hide_taskbar`, `shell_tray_host`, `shell_win_key`, `shell_own_switcher`, `dock_reserve`, and `dock_all_monitors` all `false`, plus `RUSTYFILES_GLASS_STATS=1`):

| Config | CPU (% 1 core) | Kernel (% 1 core) | `TppWorkerThread` | `rf-glass` | 3D GPU | Handles | Threads | Private Mem |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `cover-glass` (`cover=true, opaque=false`) | 18.43% | 17.65% | 13.74% | 3.75% | 0.90% | 2,525 | 122 | 210.4 MB |
| `nocover-glass` (`cover=false, opaque=false`) | 16.86% | 15.46% | 12.65% | 2.81% | 0.61% | 2,466 | 104 | 106.9 MB |
| `nocover-opaque` (`cover=false, opaque=true`) | 0.62% | 0.31% | 0.31% | — | 0.03% | 1,576 | 85 | 61.2 MB |

Sampling active `TppWorkerThread` call stacks with `StackWalk64` + PDB symbols on the test process (`nocover-glass`, `RUSTYFILES_GLASS_BG_FPS=1`, 50 samples):

- **24/25 active samples** were inside `ntdll!ZwQuerySystemInformation` ← `KERNEL32!CreateToolhelp32Snapshot` ← `rf_win::dock::identity::process_names` ← `ids_in_use` ← `with_implicit_ids` ← `running_groups_on` ← `rf_app::dock::task_feed::running_groups` ← `MiddleIsland::refresh`.
- **1/25** was `Process32NextW` from the same call stack.
- (Remaining 25 were parked in `NtWaitForWorkViaWorkerFactory`.)

Direct microbenchmark on this machine (~555 processes):

- `CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0)`: **155–285 ms per call** (pure kernel)
- `EnumProcesses`: **0.29–0.52 ms per call** (`21.6–23.8 ms` even when opening all ~378 accessible processes uncached)

So a single taskbar refresh every 1.2–2.0 s pins 10–18% of one CPU core in kernel mode.

### Other root causes identified on `main` (`1c5cae044`)

1. **`crates/rf-win/src/dock/identity.rs:179` (`process_names`)**: Calls uncached `CreateToolhelp32Snapshot` on every `running_groups_on()` refresh (via `with_implicit_ids`).
2. **`crates/rf-win/src/dock/remote_session.rs:160` (`snapshot_processes`)**: Also calls `CreateToolhelp32Snapshot` every 2 s whenever `capture_mode() != CaptureMode::Session` (Windows 10, pre-24H2, or fallback after GPU reset).
3. **`crates/rf-glass/src/engine.rs:2544` (`access_tick`)**: Spawns a new `rf-glass-access` OS thread and initializes/uninitializes a WinRT MTA apartment every 10 s forever (~8,640 threads/day).
4. **`crates/rf-glass/src/engine.rs:1477` (`frame_wait_unheld_ms`)**: Uses `QUIET_WAIT_MS` (50 ms) instead of `rest::BEHIND_QUIET_WAIT_MS` (100 ms) in `CaptureMode::Session` when `none_in_front()` and any frame touched a glass window within the last 1 s — keeping the engine at ~18 turns/s even with `RUSTYFILES_GLASS_BG_FPS=1` and 0 draws presented.
5. **`crates/rf-win/src/dock/toastpos.rs:163` & `crates/rf-win/src/tasklist.rs:776`**: Missing `WINEVENT_SKIPOWNPROCESS` (and `toastpos::is_shell_overlay` calls `GetClassNameW` + allocates a `String` before checking `WS_EX_TOPMOST`).
6. **`crates/rf-app/src/shell/cover.rs:1041` / `desktop/view.rs:437`**: Creates a separate 5-thread `ImageCache::new_foreground` (`ThumbPool`) per monitor instead of sharing one across cover windows (10 `rf-thumb-*` threads on 2 monitors).

### Additional follow-up items (not changed in the companion PR)

- **`crates/rf-glass/src/crossproc.rs:68` (`SCAN_EVERY = 100 ms`)**: Runs `EnumWindows` + `GetClassLongPtrW` + `GetPropW` across all ~658 top-level windows 10×/s (~1.4–4.3 ms per scan), accounting for ~2–3% CPU on `rf-glass` even at `RUSTYFILES_GLASS_BG_FPS=1` with 0 draws presented.
- **`crates/rf-glass/src/rest.rs:25` (`BEHIND_FPS = 20.0`)**: Capturing and copying full-monitor frames at 20 fps behind non-dock windows accounts for ~0.6–1.25% continuous 3D GPU (vs 0.11% at `BG_FPS=1` and 0.03% when opaque).
- **D3D11 device overhead in glass mode**: Attaching HyperGlass adds +16 `amdxx64.dll` threads (32 vs 16), ~+890 handles (2,466 vs 1,576), and ~+46 MB private memory.
- **`crates/rf-win/src/drives.rs:401,708` (`external_bus`)**: `eject_view::read_drives()` opens every fixed drive letter and runs `IOCTL_STORAGE_QUERY_PROPERTY` every 3 s.
- **`crates/rf-win/src/trayhost/lifecycle.rs:14`**: `TICK_MS = 250 ms` wakes `rf-tray-host` 4×/s just to drive 4 s and 5 s modulo counters.
- **`RefCell already borrowed` at `window.rs:2023` / `rf-app/src/lib.rs:2419`** observed in v1.3.5 log during WGC startup / GPU recovery.

I have a minimal fix ready for items 1–6 (cutting `TppWorkerThread` load by ~86–90%, total idle CPU in half, and kernel time by ~55–61%) and will open a PR linking this issue.
