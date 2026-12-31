---
title: "[Bug] Sustained kernel CPU burn when SystemProcessInformation exceeds 50 ms (no ProcessQuery backoff)"
repository: Ray-lea/Argus
issue_number: 1284
url: https://github.com/Ray-lea/Argus/issues/1284
submitted: 2026-12-31
status: submitted
media: none
---
On a Windows 11 system where another process has leaked a large number of handles (causing `NtQuerySystemInformation(SystemProcessInformation)` to take ~120–200 ms of kernel CPU per call), `argus-admin.exe` keeps calling `SystemProcessInformation` on every 1 s sampling tick with no backoff, burning ~22–36% of a CPU core continuously in kernel mode even while the main window is hidden in the tray.

### What happened

**Actual result:**
While running Argus 0.9.2 elevated (`argus-admin.exe`) with the main window hidden in the tray (`window=tray`, `taskbarMonitor.enabled=true`), `argus-admin.exe` continuously consumes ~22–36% of one CPU core almost entirely in Windows kernel mode (privileged time):

- Over a 215 s window (`2026-12-31 03:01:20` to `03:04:55 -06:00`), `argus-admin.exe` accumulated `+48.4 s` total CPU (**22.5%** of 1 core), of which **`+46.4 s` was kernel/privileged time (21.6% of 1 core, 95.9% kernel share)** and `+2.0 s` was user time (0.9%).
- Individual 10 s deltas measured **27.8%** of 1 core (**26.4–27.2%** kernel, 0.6–1.4% user), and earlier Task Manager/process snapshots recorded **25.8–36%** of 1 core.
- Total accumulated CPU since `2026-12-26 14:36:24 -06:00`: **25,691.1 s** (**22,526.9 s** kernel).
- `argus-service.exe` over the same windows uses only **0.3–0.6%** CPU.
- `argus-admin.exe` also shows `R=41–60/s`, `W=108–155/s`, `O=49–88/s`, and `PF=456–465/s` while idle (note: in a 3 s paired measurement, `argus-admin` `W=107.7/s` / `R=41.3/s` closely mirrored `explorer.exe` `R=106.0/s` / `W=38.0/s`, consistent with `argus-taskbar-parts` UI Automation polling `explorer.exe` every `1 s`; that appears separate from the kernel CPU burn).

**Expected result:**
When `NtQuerySystemInformation(SystemProcessInformation)` becomes persistently slower than `WAIT_BUDGET` (50 ms), `ProcessQuery` should back off (matching how Argus already backs off slow disk queries, energy meters, and Hyper-V clocks) rather than re-dispatching the expensive kernel walk on every single tick, while `process-roster` (`SystemBasicProcessInformation`, ~0.2 ms) continues updating live process additions and exits.

### Root cause analysis

1. In `crates/argus-core/src/process/query.rs` (unchanged in behavior between `v0.9.2` and `main` at `71c9b3f3`), `ProcessQuery` times out after `WAIT_BUDGET = 50 ms` and enters `QueryState::Delayed`. On the very next tick, `prefetch()` accepts the slow reply and **unconditionally dispatches a new `SystemProcessInformation` call** without measuring its duration or applying any cooldown/backoff.
2. On this host, `olk.exe` (Microsoft Outlook, started `2026-12-29 00:41:58 -06:00`) holds **~114,585 handles** with only **~30 live threads**. That single process dominates kernel-mode process-query latency:

| Isolated unprivileged measurement (same host, ~564–582 processes, ~10.9k–11.3k threads) | Avg wall | Avg kernel | Notable detail |
| --- | ---: | ---: | --- |
| `NtQuerySystemInformation(SystemProcessInformation)` (class 5) | 172.85–200.85 ms | 140.63–187.50 ms | `0` R/W/O ops, ~1.24–1.27 MB |
| `NtQuerySystemInformation(SystemBasicProcessInformation)` (class 252) | 0.068–0.17 ms | 0.00 ms | `0` R/W/O ops, ~45 KB |
| `GetProcessIoCounters` (392 cached handles) | 57.49 ms | — | **51.89 ms on `olk.exe` alone** |
| `QueryProcessCycleTime` (392 cached handles) | 24.37 ms | — | **18.48 ms on `olk.exe` alone** |
| `GetProcessTimes` (392 cached handles) | 22.09 ms | — | **19.39 ms on `olk.exe` alone** |
| `GetProcessMemoryInfo(EX2)` (392 cached handles) | 2.16 ms | — | — |
| `GetProcessHandleCount` (392 cached handles) | 0.94 ms | — | — |
| Warm PDH `EnergyMeter` / `ProcInfo` / `GpuPdh` | 3.0 / 0.7 / 0.9 ms | 0.0 / 0.0 / 3.1 ms | `0` R/W/O ops |

3. Because `taskbarMonitor.enabled = true`, `shell::sampling_state` intentionally returns `WindowState::Shown` (`pace=foreground`, `interval_ms=1000`, `background=false`) even when the main window is hidden in the tray, so `ProcessQuery` runs every 1 s (and would run every 500 ms at a 0.5 s refresh interval).
4. Secondary observation: `argus-core`'s `sampling_cadence` example on `main` (`71c9b3f3`, unprivileged, `argus-core` at `opt-level=2`) reproduces the exact same slow `process-query` calls (`115.8–200.9 ms`, `process-roster` `0.21–0.33 ms`) and burned **28.69% kernel CPU (33.19% total)** over 25 s.

### Steps and frequency

- **Frequency:** Every time (continuous while `NtQuerySystemInformation(SystemProcessInformation)` exceeds 50 ms)
- **Window state:** In tray (`window=tray`, `taskbar=1`, `pace=foreground`, `interval_ms=1000`)
- **Reproduction:**
  1. Run Argus with `taskbarMonitor.enabled = true` (or keep the main window visible) at a 1 s (or 0.5 s) refresh interval.
  2. Have a process on the host that causes `NtQuerySystemInformation(SystemProcessInformation)` to exceed 50 ms (here: `olk.exe` with ~114k handles).
  3. Observe `argus.log` emitting `WARN process query: exceeded 50 ms; retaining reply for next poll` with `suppressed_repeats=824..900` every 15 minutes (~100% of ticks), and sustained ~22–36% kernel-mode CPU on `argus-admin.exe`.
  4. Reproducible unprivileged on `main` (`71c9b3f3`) with `cargo run -p argus-core --example sampling_cadence -- 35 --trace`.

### Diagnostic information

- Argus version (installed): `0.9.2` (running binary sha256=`839be7cef06f5ce3321eb036329ff177396bd10995528fd63c2571c21d61eb1f`)
- Repro source checked: `main` at `71c9b3f3` (`0.10.1`)
- Windows version: Windows 11 26H2 (build 26300.10253), x86_64
- Installation: Installed (`C:\Program Files\Argus`), privileged service `0.9.2` running
- Running privilege: Administrator (`argus-admin.exe`, elevated split token, `parent` launcher exited); repro benchmark run as standard user
- Replace Task Manager: conflict (`Debugger differs from the current Argus configuration`)
- Kernel sensors: enabled (`kernelSensors: true`)
- AI access: enabled (`aiAccess: true`)
- CPU: AMD Ryzen 7 5700G with Radeon Graphics (8 physical / 16 logical)
- Memory: 63.8 GB
- GPU: AMD Radeon RX 6600 XT (2 displays)
- Language: `en-US`, renderer: `GPUI`, hardware acceleration: `true`

### Logs and attachments

Time zone: **UTC-6 (`-06:00`)**. Incident spans `2026-12-29T06:00:48-06:00` through `2026-12-31T03:13:31-06:00` (`argus.log`, 302 total `process query` warning lines).

Note on timeline:
- `2026-12-26T14:36:24-06:00`: `argus-admin.exe` started — **0** `process query` warnings for ~63 hours.
- `2026-12-29T00:41:58-06:00`: `olk.exe` started.
- `2026-12-29T06:00:48-06:00`: first `process query: exceeded 50 ms` warning.
- `2026-12-29` afternoon onward through `2026-12-31T03:13:31-06:00`: `suppressed_repeats` reaches `824–900` per 15 minutes (~100% of 1 s ticks). Math check: ~127,680 s × ~0.175 s/s ≈ 22,344 s vs. 22,526.9 s actual accumulated kernel CPU.

Excerpts from `argus.log` (no account names, SIDs, or user paths):

```text
2026-12-26T14:36:24.569-06:00 INFO environment: Windows 11 26H2 (build 26300.10253), arch x86_64, renderer GPUI, administrator (elevated split token), language en-US
2026-12-26T14:36:24.575-06:00 INFO Argus 0.9.2 started; renderer=GPUI; hardware_acceleration=true; graphics_adapter=auto; hidden=false; entry=none; isolated_test=false
2026-12-26T14:36:24.596-06:00 INFO cpu topology: 8 physical, 16 logical; windows_efficiency=0..0; cpuid_hybrid=false; source=Windows; hybrid cores: P=0, E=0, LP-E=0
2026-12-26T14:36:24.615-06:00 INFO running binary: sha256=839be7cef06f5ce3321eb036329ff177396bd10995528fd63c2571c21d61eb1f
2026-12-26T14:36:24.617-06:00 INFO privileged service: running (same release version)
2026-12-26T14:36:24.673-06:00 INFO DirectX adapter selected; index=0; feature_level=0xB100; display_outputs=2
2026-12-29T06:00:48.531-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=0
2026-12-29T06:02:52.549-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=0
2026-12-29T06:06:07.537-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=1
2026-12-29T15:47:40.545-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=146
2026-12-29T16:06:05.534-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=442
2026-12-30T21:38:13.164-06:00 INFO memory: process reason=hourly uptime_s=370908 unit=MiB commit=123.0 ws=97.8 peak_ws=241.1 peak_commit=259.7 private_ws=31.8 handles=1378 threads=66 gdi=68 user=47 heaps=7 rust=49.6 blocks=64040 rust_peak=72.8 gap=73.4 heap_commit=87.4 heap_alloc=69.8 private=117.7 mapped=132.4 image=197.2 regions=2447 largest=14.5
2026-12-30T21:38:13.164-06:00 INFO memory: activity reason=hourly uptime_s=370908 page=components window=tray locked=0 session=console screen=on power=awake displays=2 desktop=0 taskbar=1 main=1 popup=1 desk_windows=0 taskbar_windows=1 pace=foreground paused=0 sample_age_s=0 interval_ms=1000 samples=21603 draws=0 presents=0 non_ok=0 occluded=0 losses=0 layers=0 mono=1/1.0 color=2/5.0 subpixel=1/4.0 spares=0/0.0
2026-12-31T02:13:27.801-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=869
2026-12-31T02:28:27.809-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=852
2026-12-31T02:43:28.815-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=899
2026-12-31T02:58:29.814-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=900
2026-12-31T03:13:31.747-06:00 WARN process query: exceeded 50 ms; retaining reply for next poll; source=process/query.rs:219; suppressed_repeats=824
```

Sample `sampling_cadence --trace` phase timings (`main` at `71c9b3f3`, unprivileged):

```text
phase=process-query; elapsed_us=156980
phase=process-query; elapsed_us=122307
phase=process-query; elapsed_us=143641
phase=process-roster; elapsed_us=214..330
phase=gpu; elapsed_us=8739..10568
phase=cpu-counters; elapsed_us=1167..14487
phase=network; elapsed_us=2236..10457
phase=gpu-processes; elapsed_us=1751..3035
phase=app-windows; elapsed_us=1394..3288
```

### Additional environment

- Note: I did not elevate to capture an ETW/WPR kernel stack of `argus-admin.exe` directly; instead, the isolated unprivileged `NtQuerySystemInformation` and `sampling_cadence` probes directly reproduced the slow `process-query` kernel CPU time.
- Separate follow-up observations (not part of the proposed `ProcessQuery` backoff fix):
  1. When `taskbarMonitor.enabled = true` and the main window is hidden in the tray, `shell::sampling_state` returns `WindowState::Shown`, so `collector.set_background(false)` also keeps per-process priority/QoS queries, `work_units`, and `window_icons` running every 1 s even though none of `monitors::Metric`'s 24 variants read `snapshot.processes` (only the tray hover card uses `processes`).
  2. `argus-taskbar-parts` runs UI Automation against `explorer.exe` every `1 s`, which likely accounts for the `~108 W/s` / `~41 R/s` idle I/O mirroring `explorer.exe`.
- AI assistance disclosure: This report and its diagnostic analysis were prepared with AI assistance (Antigravity / Gemini) using live local process telemetry, `argus.log`, and unprivileged `argus-core` reproduction benchmarks.
