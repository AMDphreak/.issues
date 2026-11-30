---
title: "Unsynchronized traversal of live threads' fiber stacks in scanSuspendedFibers"
repository: dlang-supplemental/tgc
issue_number: 9
url: https://github.com/dlang-supplemental/tgc/issues/9
submitted: 2026-11-30
status: submitted
media: none
---

`scanSuspendedFibers` and `scanSuspendedFibersInto` walk `ThreadBase.sm_tbeg` (`t.m_curr` / `w.within`) and read `StackContext.tstack` across all threads without stopping non-member or sibling threads. Because druntime's `Fiber.call()` and `Fiber.yield()` mutate `m_curr`, `within`, and `tstack` without holding `ThreadBase.slock`, this creates a data race against active fiber switching on other threads.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.scanSuspendedFibers()` (lines 2043–2075)
  - `ThreadGC.scanSuspendedFibersInto()` (lines 2094–2116)

## Root cause

1. `ThreadBase.slock` only synchronizes adding/removing `ThreadBase` and `StackContext` nodes on `sm_tbeg` / `sm_cbeg`.
2. In druntime (`core/thread/fiber/base.d`), fiber context switching (`pushContext`, `popContext`, updating `m_curr`, `within`, and `tstack`) does not acquire `slock`; it relies on `t.m_lock` + stop-the-world suspension.
3. During a private `collectHeap` (no other threads suspended) or a `collectRegion` (non-member threads still running):
   - `running(c)` reads `t.m_curr` and `w.within` on running threads while those pointers are being mutated non-atomically.
   - `c.tstack` is loaded twice (line 2065 check and line 2069 `scanRange` call) without caching, and another thread can resume fiber `c` immediately after `running(c)` returns `false`, causing `scanRange` to read an actively mutating stack or a torn `tstack`.

## Suggested fix

This touches an architectural boundary in `tgc`: without STW, a thread cannot safely inspect arbitrary global `StackContext` nodes that another running thread may resume at any instant. Possible directions:
- Track fiber ownership per thread/region (e.g., only scan suspended fibers owned by the collecting thread or by members of the region being collected), or require fibers that migrate across threads to live in a shared region whose members are parked during collection.
- At minimum as a defensive mitigation, snapshot `tstack`/`bstack` into locals and verify `c` is not transitioning (`m_lock`) where possible, though true race-freedom requires ownership/membership tracking rather than scanning all global `sm_cbeg` entries unsynchronized.
