---
title: "OutOfMemoryError unwind leaks locks and leaves parked region members suspended"
repository: dlang-supplemental/tgc
issue_number: 8
url: https://github.com/dlang-supplemental/tgc/issues/8
submitted: 2026-11-30
status: submitted
media: none
---

Multiple lock-holding paths in `tgc` call `osAlloc`, `OsVec.push`/`insertAt`, `Pool.create`, or `Array.insertBack` without `scope (exit)` unlock guards. Because `onOutOfMemoryError()` throws a catchable `OutOfMemoryError` in D, an allocation failure leaves spinlocks and druntime mutexes permanently locked — and during `collectRegion` leaves parked member threads suspended forever.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `registerPool()` (lines 293–299: `heap.structLock`, `globalLock`)
  - `Region.addMember()` (lines 521–525: `r.lock`)
  - `ThreadGC.addRoot()` / `addRange()` (lines 948–950, 987–989: `rootsLock`)
  - `ThreadGC.regionAllocBlock()` (lines 1211–1218: `r.lock`)
  - `ThreadGC.collectRegion()` (lines 1231–1352: `regionCollectLock`, `r.lock`, `slock`, `rootsLock`, `orphanLock`, `m.heap.structLock`, plus parked member resume)
  - `_d_tgc_region_create()` (lines 2314–2318: `regionsLock`)
- `source/core/internal/gc/impl/tgc/pool.d`:
  - `Pool.create()` (lines 185–189: leaks `meta` if the second `osAlloc` for `pool.base` throws)

## Root cause

`test/tgc_correctness.d` (lines 291–295) relies on `OutOfMemoryError` being catchable after an oversized allocation request. However, if `GC.malloc` / `Region.malloc` / `Region.create` / `GC.addRoot` / `collectRegion` triggers OOM inside a locked region, D unwinds past manual `.unlock()` calls, permanently wedging the collector. In `collectRegion`, an OOM while growing `r.parked` or `rh.stack` (during marking) also skips `druntimeResume` for every parked member thread.

## Suggested fix

- Use `scope (exit)` guards for every lock acquisition (and for resuming any threads in `r.parked` plus resetting `rh.collecting` / `own.redirect` in `collectRegion`).
- In `Pool.create()`, free `meta` if `os_mem_map(pool.poolBytes)` returns `null` before calling `onOutOfMemoryError()`.
- In `collectRegion()`, handle mark-stack overflow without calling `osAlloc` while threads are suspended (e.g., mark-stack overflow fallback scan, as druntime's conservative GC does).
