---
title: "Cross-thread data races on Pool metadata in lookupGlobal/Pool.locate and changeAttr"
repository: dlang-supplemental/tgc
issue_number: 7
url: https://github.com/dlang-supplemental/tgc/issues/7
submitted: 2026-11-30
status: submitted
media: none
---

Cross-thread queries and attribute updates (`GC.query`, `GC.addrOf`, `GC.sizeOf`, `GC.getAttr`, `GC.setAttr`, `GC.clrAttr`) race with the owning thread's non-atomic mutations to `Pool.kind`, `Pool.info`, and `Pool.attr`. In particular, `lookupGlobal` can observe inconsistent large-block page tables and `changeAttr` can resurrect a freed slot's `A_ALLOC` bit or lose attribute updates.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.lookupGlobal()` (lines 1461–1469)
  - `ThreadGC.changeAttr()` (lines 1471–1502)
  - `ThreadGC.allocBlock()`, `allocLarge()`, `freeLocal()`, `releaseLarge()`, `sweep()`
- `source/core/internal/gc/impl/tgc/pool.d`:
  - `Pool.locate()` (lines 279–307)

## Root causes

1. **`Pool.locate` under `globalLock` races with owner page-table updates:** `globalLock` only synchronizes inserting/removing pools in `globalIndex`, not the owning thread modifying `pool.kind`, `pool.info`, and `pool.attr`.
   - In `releaseLarge` (lines 1889–1894), `kind[pg]` and `info[pg]` are cleared before `kind[pg + 1]` and `attr[pg * GRANS_PER_PAGE]`. A concurrent `lookupGlobal` on a continuation page can follow `PG_CONT` back to `pg`, see `A_ALLOC` still set, and read `info[pg] == 0` (reporting a live block of size 0).
   - In `allocLarge` (lines 1825–1831), `kind[r.pg + k] = PG_CONT` is written before `info[r.pg + k] = k`, allowing a concurrent reader to subtract a stale or zero `info` value.
2. **`changeAttr` races with non-atomic owner writes and skips `r.lock`:**
   - For non-local blocks (lines 1487–1501), `changeAttr` uses atomic CAS on `pool.attr[b.gran]`, while the owning thread (`freeLocal`, `allocBlock`, `resizeInPlace`, `sweep`) uses plain non-atomic stores to `pool.attr[gran]`.
   - The CAS loop does not check `if (!(oldv & A_ALLOC)) break;`, so a concurrent `freeLocal`/`sweep` clearing `attr` to `0` can be overwritten by `changeAttr` or leave attribute bits set on a free slot.
   - Region blocks are also modified under `globalLock` rather than `r.lock`, racing with region allocations and sweeps.

## Suggested fix

- For region blocks, route `changeAttr` (and ideally cross-thread queries) through `lockRegionOf` so `r.lock` serializes access cleanly.
- In `releaseLarge`, clear `attr[pg * GRANS_PER_PAGE]` *first* (with release semantics) before clearing `kind`/`info`; in `allocLarge`, write `info` before `kind` and set `attr` with `A_ALLOC` last.
- In `changeAttr`, abort if `!(oldv & A_ALLOC)` and define clear synchronization (or atomic operations / `structLock`) for cross-thread attribute mutation on private blocks.
