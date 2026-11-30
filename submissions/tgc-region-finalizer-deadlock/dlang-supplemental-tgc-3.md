---
title: "Region finalizers can AB-BA deadlock, report GC.inFinalizer() == false, and GC.collect() runs regions inside private finalizers"
repository: dlang-supplemental/tgc
issue_number: 3
url: https://github.com/dlang-supplemental/tgc/issues/3
submitted: 2026-11-30
status: submitted
media: none
---

Region finalizers currently execute while the collecting thread still holds the region lock (`r.lock`) after releasing `regionCollectLock`, without marking the calling thread's `tlsHeap.inFinalizer` flag. This breaks `GC.inFinalizer()`, permits allocations and frees during region finalization, and allows an AB-BA deadlock between `r.lock` and `regionCollectLock` (or between two regions' locks). Separately, `ThreadGC.collect()` still triggers region collections when invoked from inside a private finalizer.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.collect()` (lines 633–641)
  - `ThreadGC.free()` (lines 835–855)
  - `ThreadGC.inFinalizer()` (lines 1054–1057)
  - `ThreadGC.collectRegion()` (lines 1331–1352)
  - `ThreadGC.sweep()` (lines 2195–2215)

## Root cause

1. In `collectRegion(R1)`, `regionCollectLock` is unlocked at line 1331 before `sweep(R1.heap)`, while `R1.lock` remains held until line 1352.
2. `sweep(R1.heap)` sets `R1.heap.inFinalizer = true`, leaving `tlsHeap.inFinalizer == false` on the thread executing the finalizer.
3. Because `inFinalizer()` checks `tlsHeap.inFinalizer`:
   - `GC.inFinalizer()` returns `false` inside a region finalizer.
   - `GC.free()` on a private block is not ignored, and `new` / `GC.malloc()` allocates on `tlsHeap` (since `own.redirect` was temporarily cleared to `null`).
   - If the finalizer calls `R2.collect()` or `GC.collect()` (while the thread belongs to another region `R2`), it tries to acquire `regionCollectLock` while still holding `R1.lock`. Any other thread calling `R1.collect()` acquires `regionCollectLock` first and waits on `R1.lock` — producing an AB-BA deadlock.
   - Similarly, touching `R2` (`GC.free` / `R2.malloc`) from `R1`'s finalizer acquires `R2.lock` while holding `R1.lock`, deadlocking against `R2`'s finalizer touching `R1`.
4. In `ThreadGC.collect()`, `collectHeap(heap)` returns early when `heap.inFinalizer` is true, but the loop immediately after (lines 639–640) still runs `collectRegion` for every region in `heap.regions`.

## Suggested fix

- Track per-thread finalizer state (e.g., set `tlsHeap.inFinalizer = true` or a thread-local `inFinalizerDepth` counter) across `sweep()` for both private and region sweeps, and check it at the top of `ThreadGC.collect()`, `collectRegion()`, `allocBlock()`, `regionAllocBlock()`, `realloc()`, `reserve()`, and `free()`.
- Avoid holding `R1.lock` across user finalizers if possible (e.g., collect dead finalizable objects into a temporary list during Pass 1/Pass 2, release `R1.lock`, and run finalizers outside region locks), or strictly reject all GC/region operations while `inFinalizerDepth > 0`.
