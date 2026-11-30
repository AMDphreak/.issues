---
title: "Orphan heaps leak if mainHeap exits or stays idle, and runFinalizers skips regions/orphans/other threads"
repository: dlang-supplemental/tgc
issue_number: 13
url: https://github.com/dlang-supplemental/tgc/issues/13
submitted: 2026-11-30
status: submitted
media: none
---

Two lifecycle paths assume the calling/initializing thread can handle everything locally: orphan heaps from exited threads are only ever adopted by `mainHeap` (which leaks forever if that thread exits or stops collecting), and `runFinalizers` for shared-library unload only scans `currentHeap()`, skipping regions, orphans, and other threads' heaps.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `currentHeap()` (lines 314–325)
  - `ThreadGC.runFinalizers()` (lines 1022–1052)
  - `ThreadGC.cleanupThread()` (lines 1192–1193)
  - `ThreadGC.collectHeap()` (lines 1971–1973)
  - `ThreadGC.collectRegion()` (lines 1314–1315)

## Root causes

1. **Orphan heaps leak indefinitely if `mainHeap` exits or stays idle:**
   - `mainHeap` is set to whichever thread first calls `currentHeap()` (line 320). If a non-main worker thread initializes the GC first and later exits, `cleanupThread` returns early on `if (h is mainHeap) return;` — leaving `mainHeap` permanently abandoned so no thread ever adopts `orphanList` again.
   - Even when the real main thread owns `mainHeap`, if the main thread stays idle (e.g., waiting on worker threads or running a non-allocating event loop) while workers are spawned and exit, `orphanList` grows without bound, finalizers on exited threads never run, and every `collectRegion` pause grows linearly because line 1314 scans all of `orphanList` while region members are parked.
2. **`runFinalizers` (DLL / `.so` unload) misses regions, orphans, and other threads:**
   - When druntime unloads a shared library, it calls `GC.runFinalizers(segment)` so objects whose finalizer code lives in that segment are finalized before the code pages are unmapped.
   - `ThreadGC.runFinalizers` only iterates `currentHeap().index.pools`, missing all `regionTable` heaps, `orphanList`, and other threads' heaps. Any unfinalized object in those heaps will jump into unmapped memory on a later sweep.

## Suggested fix

- **Orphan adoption:** Allow any collecting thread (or a dedicated reclamation trigger / threshold) to adopt or sweep eligible orphans, or ensure `mainHeap` is explicitly bound to the real main thread (and if `mainHeap` exits, transfer adoption responsibility rather than dropping it).
- **`runFinalizers`:** Also finalize matching objects in `regionTable` (under each region's lock) and `orphanList` (under `orphanLock`), and document or coordinate how other live threads handle shared-library unload (e.g., via a brief STW or per-thread drain).
