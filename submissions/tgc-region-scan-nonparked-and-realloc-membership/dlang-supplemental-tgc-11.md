---
title: "collectRegion scans non-parked members without structLock and GC.realloc ignores region membership/redirect invariants"
repository: dlang-supplemental/tgc
issue_number: 11
url: https://github.com/dlang-supplemental/tgc/issues/11
submitted: 2026-11-30
status: submitted
media: none
---

There are two region-membership safety gaps in `collectRegion` and `GC.realloc`. First, `collectRegion` scans non-parked members' heaps after releasing `structLock`, which races if a member was detached via `thread_detachThis()` or failed to suspend. Second, `GC.realloc` does not check region membership on region blocks and inconsistently redirects private blocks into `heap.redirect` only when they cannot resize in place.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.realloc()` (lines 753–790)
  - `ThreadGC.collectRegion()` (lines 1252–1286, 1311–1313)

## Root causes

1. **`collectRegion` scans non-parked members unsynchronized:**
   - If a member is skipped at line 1260 (`!threadListed(m.thread) || !m.thread.isRunning` — note that druntime's `thread_detachThis()` removes the thread from `sm_tbeg` without calling `GC.cleanupThread`) or `druntimeSuspend` returns `false` (line 1275), that thread is **not** parked.
   - Line 1286 unlocks `m.heap.structLock` for all members, and line 1313 unconditionally calls `scanHeapContents(r.members.ptr[i].heap, rh)`, racing with any still-running detached thread mutating `m.heap.index` or unmapping pools.
2. **`GC.realloc` membership and redirect inconsistencies:**
   - **Region blocks (lines 765–790):** `realloc` does not verify that the calling thread is a member of `r`. A non-member calling `GC.realloc(p, ...)` releases `r.lock` (line 780) and calls `allocObject(heap, r, ...)` which can trigger `collectRegion(r)`. Because the non-member's stack is not scanned, `p` can be collected and reallocated by another thread before `memcpy(np, p, ...)` reads it and before `freeLocal(r.heap, b)` frees the newly-reused slot.
   - **Local blocks (lines 753–763):** When `resizeInPlace` returns `false`, line 759 calls `malloc(size, bits, ti)`, which honors `heap.redirect`. Calling `GC.realloc` on a private block inside `r.enter()` silently moves it into `r` only when it cannot resize in place, whereas region blocks explicitly stay in `r` via `allocObject(heap, r, ...)`.

## Suggested fix

- In `collectRegion`, only scan `m.heap` for members that are `self` or were actually parked (or hold `m.heap.structLock` across `scanHeapContents` if scanning an unparked/exited heap).
- In `GC.realloc`, either require membership for region blocks (matching `_d_tgc_region_malloc`) or pin/handle non-member reallocs safely (like foreign private blocks); and for local private blocks on line 759, call `allocObject(heap, null, size, bits, ti, false)` so private blocks stay private consistently.
