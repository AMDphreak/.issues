---
title: "fix(core): back off repeated slow SystemProcessInformation queries"
repository: Ray-lea/Argus
pull_number: 1285
url: https://github.com/Ray-lea/Argus/pull/1285
submitted: 2026-12-31
status: submitted
media: none
---
## 改动概述 / Summary

Hi! On Windows systems where `NtQuerySystemInformation(SystemProcessInformation)` becomes persistently slower than 50 ms (for example, when another process holds ~100k+ leaked handles), `ProcessQuery` currently re-dispatches another full kernel walk on every sampling tick, burning 18–36%+ of a core in kernel mode continuously — even while Argus is hidden in the tray with the taskbar monitor enabled.

This PR adds a small duty-cycle cooldown inside `ProcessQuery`:

- Measure each `SystemProcessInformation` query's duration on the worker thread.
- After two consecutive queries exceed `WAIT_BUDGET` (50 ms), wait `20×` the last query's duration (capped at 8 s, below `cache_expired`'s 10 s staleness window) before dispatching the next query.
- Keep `process-roster` (`SystemBasicProcessInformation`, ~0.2 ms) and cached counters running during cooldown, and reset the cooldown immediately as soon as a query finishes within 50 ms.

Tradeoff: during sustained slowness, per-process counters refresh every 1.2–8 s (proportional to the kernel call cost) instead of every tick, while process additions/exits stay live via the roster and rows stay below the 10 s staleness threshold. Happy to adjust the threshold, multiplier, or cap to match your preference.

## 改动原因 / Motivation

Closes #1284

On a Windows 11 26H2 (build 26300.10253) host where `olk.exe` held ~114,585 handles with ~30 live threads, `NtQuerySystemInformation(SystemProcessInformation)` took 173–201 ms of kernel CPU per call (vs. 0.068–0.17 ms for `SystemBasicProcessInformation`), causing `argus-admin.exe` to accumulate 22,526.9 s of kernel CPU (22–36% of one core continuously) with `process query: exceeded 50 ms` firing on ~100% of 1 s ticks (`suppressed_repeats=824..900` per 15 min).

Expected result: sustained slow `SystemProcessInformation` calls should cool down to cap kernel CPU overhead while keeping the UI, roster, and system/hardware sensors responsive, and recover immediately once the slow condition clears.

## 改动思路 / Approach

This follows the same idea as Argus's existing slow-query backoffs for disks, energy meters, and Hyper-V clocks, kept entirely self-contained in `crates/argus-core/src/process/query.rs` with zero cross-crate API or IPC changes:

- `slow_cooldown(elapsed, &mut slow_streak)`:
  - `elapsed <= WAIT_BUDGET` (50 ms): resets `slow_streak = 0`, returns `None` (no change on healthy machines).
  - 1st slow query: increments `slow_streak = 1`, returns `None` (a single scheduling hitch never skips a tick).
  - 2nd+ consecutive slow query: returns `(elapsed * 20).min(8 s)`, targeting ~5% max of one core while staying below `cache_expired`'s 10 s staleness threshold.
- `Reply` records `elapsed` and `finished_at` around `query(&mut buffer)` (before the debug fault-injection delay, so existing delay hooks do not trip backoff).
- `accept()` updates `cooldown_until` before matching `reply.result`, so slow failing kernel calls also cool down.
- `dispatch()` checks `started < until` and returns `QueryState::Ready { started, reply: fallback }` so completed slow replies are still delivered immediately without launching the next query early.

## 改动明细 / Changes

- `crates/argus-core/src/process/query.rs`:
  - Added `SLOW_STREAK_THRESHOLD` (`2`), `SLOW_QUERY_DUTY_FACTOR` (`20`), `MAX_SLOW_COOLDOWN` (`8 s`), and `slow_cooldown`.
  - Recorded `elapsed` and `finished_at` in `Reply` and tracked `slow_streak` / `cooldown_until` in `ProcessQuery`.
  - Added deterministic unit tests covering streak gating, cap, recovery, and non-dropping reply delivery during cooldown.
- `docs/architecture/core/process.md`:
  - Documented the sustained slow-query cooldown in the `查询线程与等待` section.

## 优化概述 / Optimizations

Back-to-back 25 s measurement of `sampling_cadence` (`target\debug\examples\sampling_cadence.exe 35 --trace`, `argus-core` compiled at `opt-level=2`, unprivileged, 3 s warmup before 25 s measurement window) on the same host (Ryzen 7 5700G 8C/16T, 63.8 GB RAM, Windows 11 26H2 Build 26300.10253, ~564–582 processes, ~10.9k–11.3k threads, `olk.exe` holding ~114.5k handles):

| Metric | Before (`main` @ `71c9b3f3`) | After (`5180b5bc`) | Change |
| --- | ---: | ---: | ---: |
| Total CPU (1 core) | 33.19% | 12.81% | **−61.4%** |
| Kernel / privileged CPU (1 core) | 28.69% | 10.12% | **−64.7%** |
| User CPU (1 core) | 4.50% | 2.69% | −40.2% |
| `process-query` (`NtQSI(5)`) calls | 27 | 8 | **−70.4%** |
| `process-query` avg wall ms | 188.6 ms | 164.2 ms | — |
| Other I/O ops/s | 805.9/s | 449.5/s | −44.2% |
| Page faults/s | 1,078.3/s | 537.8/s | −50.1% |
| Read ops/s | 6.8/s | 2.6/s | −61.8% |
| Write ops/s | 27.4/s | 26.0/s | −5.1% |
| Snapshots delivered | 26 | 27 | 1 Hz preserved |
| Stale samples (`> 10 s`) | 0 | 0 | 0 |
| Frames reusing cached counters | 0 | 19 | roster stayed live |

Note: `pq_calls` spans the full ~28 s process run (3 s warmup + 25 s sample window).

## 影响与依赖 / Impact and dependencies

- 影响范围 / Affected behavior: `ProcessQuery` (`argus-core`) only; no changes to healthy systems where `SystemProcessInformation` finishes in `<= 50 ms`, and no change to `shell::sampling_state` or monitor refresh cadence.
- 兼容性与权限 / Compatibility and permissions: None (no settings, history format, IPC, or privilege changes).
- 依赖 PR 与合并顺序 / PR dependencies and merge order: None.

## 改动后界面截图 / UI screenshots

No UI changes.

## 验证 / Validation

- 验证提交或构建版本 / Tested commit or build: `5180b5bc` (based on `main` @ `71c9b3f3`)
- 环境与数据来源 / Environment and data source: Windows 11 26H2 (Build 26300.10253), Ryzen 7 5700G, standard-user real collection (`sampling_cadence`) and `cargo test` unit tests.

| 命令或操作步骤 / Command or steps | 预期结果 / Expected | 实际结果与证据 / Actual result and evidence |
| --- | --- | --- |
| `cargo fmt -p argus-core -- --check` | Clean formatting | Passed |
| `cargo test -p argus-core --lib process::query` | All 6 tests pass | Passed (6 passed, 0 failed) |
| `cargo test -p argus-core --lib process::roster` | All 8 tests pass | Passed (8 passed, 0 failed, pre-final test edit; production logic unchanged) |
| `cargo test -p argus-core --lib process::lifecycle_tests` | All 9 tests pass | Passed (9 passed, 0 failed, pre-final test edit; production logic unchanged) |
| `cargo clippy -p argus-core --lib --tests -- -D warnings` | Zero warnings | Passed |
| `node scripts/release.mjs lint --message "fix(core): back off repeated slow SystemProcessInformation queries"` | Valid Conventional Commit | Passed |
| `sampling_cadence.exe 35 --trace` (before vs. after, 25 s window) | Sustained kernel CPU and `NtQSI(5)` calls drop without stale rows | Kernel CPU `28.69% -> 10.12%`, `pq_calls` `27 -> 8`, `stale_samples=0` |

- 未覆盖的场景与原因 / Unverified scenarios and reasons:
  - Did not run `pnpm docs:lint` locally (`node_modules` not installed in this checkout).
  - Did not rebuild/install elevated `argus-admin.exe` on the dev machine (per `AGENTS.md`, left elevated runtime untouched; full `sampling_cadence` collector reproduces the identical `process-query` bottleneck unprivileged).
  - Did not address the separate follow-up notes mentioned in #1284 (`collector.set_background(false)` while monitors run in tray and `argus-taskbar-parts` UIA polling).

## 提交前检查 / Checklist

- [x] 标题与提交信息符合 Conventional Commits / The title and commit messages follow Conventional Commits.
- [x] 已完成与改动范围相符的验证，并填写实际结果 / Validation appropriate to the change is complete and actual results are recorded.
- [ ] 涉及 UI 的改动已附可直接查看的改后截图，交互与显示行为修复同样适用 / N/A — no UI changes.
- [x] 涉及持续开销的改动已附对照测量 / Changes affecting ongoing resource use include comparative measurements.
- [ ] 新增或修改文案已同步全部支持的语言，遵循术语表，并通过 `pnpm i18n` / N/A — no UI text changes.
- [x] 行为变化已同步相关文档及受影响的官网演示 / Updated `docs/architecture/core/process.md` (`docs-en/` left for doc sync per `AGENTS.md`; no website demo affected).
- [ ] 依赖变化已更新 `THIRD-PARTY-NOTICES.txt` / N/A — no dependency changes.

AI assistance disclosure: This fix, its tests, and this PR description were prepared with AI assistance (Antigravity / Gemini) and verified against live local measurements, unit tests, and Clippy.
