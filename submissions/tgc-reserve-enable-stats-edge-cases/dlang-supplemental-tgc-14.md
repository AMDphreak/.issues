---
title: "Edge-case bugs in GC.reserve, GC.enable, regionAllocBlock thundering herd, tgcActive(), and stats/shrink accounting"
repository: dlang-supplemental/tgc
issue_number: 14
url: https://github.com/dlang-supplemental/tgc/issues/14
submitted: 2026-11-30
status: submitted
media: none
---

A small cluster of edge-case bugs affects `GC.reserve`, `GC.enable`, automatic region collection triggers, `tgcActive()`, and stats/shrink behavior. None of these show up in basic happy-path tests, but each can cause subtle corruption, wasted work, or wrong metrics in real workloads.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.enable()` / `disable()` (lines 623–631)
  - `ThreadGC.reserve()` (lines 822–833)
  - `ThreadGC.stats()` / `allocatedInCurrentThread()` (lines 914–925, 1059–1063)
  - `ThreadGC.profileStats()` / `collectRegion()` (lines 927–942, 1354)
  - `ThreadGC.regionAllocBlock()` (lines 1206–1220)
  - `ThreadGC.resizeInPlace()` (lines 1580, 1599–1607)
- `source/tgc/gcobj.d`:
  - `tgcActive()` (lines 21–28)

## Details

1. **`GC.reserve` bugs (lines 822–833):**
   - Does not check `heap.inFinalizer`; calling `GC.reserve` inside a finalizer mutates `heap.index.pools` during `sweep` Pass 1, shifting pool indices and skipping or double-finalizing pools.
   - `roundUpPages(size)` wraps to `0` for `size > size_t.max - 4095` (silently reserving `POOL_MIN_PAGES` instead of OOM), and `npages` is not validated against `uint.max`.
   - Ignores `heap.redirect` when inside `Region.enter()`.
2. **`GC.enable()` can drive `disableDepth` negative (lines 623–631):**
   - An unmatched `GC.enable()` decrements `disableDepth` to `-1`, so a subsequent `GC.disable()` sets it to `0` (`<= 0`) and fails to disable collection. Should clamp at `0` (CAS loop) or assert like druntime's conservative GC.
3. **Thundering herd & non-atomic threshold read in `regionAllocBlock` (lines 1206–1211):**
   - `rh.allocSinceCollect >= rh.threshold` is read non-atomically outside `r.lock`, and `collectRegion` never re-checks the threshold after acquiring `regionCollectLock`/`r.lock`. If N threads cross the threshold together, they trigger N consecutive full region collections.
4. **`tgcActive()` allocates/frees on every call when `tgc` is not active (`source/tgc/gcobj.d` lines 21–28):**
   - When another GC is active, `tgc_isActive()` remains `false`, so every call to `tgcActive()` (including `Region.create()` / `messagingRegion()`) calls `GC.free(GC.malloc(1))` — and throws `InvalidMemoryOperationError` if called from a finalizer. A one-time `__gshared bool probed` flag fixes this.
5. **Minor stats and shrink quirks:**
   - `GC.allocatedInCurrentThread()` / `GC.stats().allocatedInCurrentThread` do not count bytes the calling thread allocated into regions (`allocBlock` credits `rh.allocatedTotal`, not `tlsHeap.allocatedTotal`).
   - `GC.profileStats()` records full region collection duration (mark + sweep + finalizers) as `totalPauseTime`/`maxPauseTime`, even though member pause is only `pauseNs`.
   - `resizeInPlace` (line 1580) fails `size > b.size / 2` when shrinking a 16-byte block to `<= 8` bytes, needlessly allocating a new 16-byte block instead of staying in place; and shrinking a large block does not update `pool.searchHint`.
