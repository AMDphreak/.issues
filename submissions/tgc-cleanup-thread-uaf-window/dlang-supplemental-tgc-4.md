---
title: "Use-after-free window during thread exit between removeMember and orphanList insertion"
repository: dlang-supplemental/tgc
issue_number: 4
url: https://github.com/dlang-supplemental/tgc/issues/4
submitted: 2026-11-30
status: submitted
media: none
---

When a thread exits, `cleanupThread` removes its heap from every joined region before inserting that heap onto `orphanList`. If a region collection runs in that window, the exiting thread's private blocks are skipped by both member scanning and orphan scanning, which can prematurely free live region blocks.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.cleanupThread()` (lines 1174–1201)
  - `ThreadGC.collectRegion()` (lines 1248–1316)

## Failure scenario

1. Worker thread `W` is a member of region `R` and holds the last reference to region block `B` inside a private block `P` (allocated on `W`'s private heap, handed off to `main` via `__gshared`).
2. `W` exits and enters `cleanupThread`.
3. Lines 1186–1187 call `R.removeMember(h)`, removing `W` from `R.members`.
4. Before lines 1196–1199 acquire `orphanLock` and push `h` onto `orphanList`, another thread runs `collectRegion(R)`.
5. `collectRegion(R)` scans `R.members` (`W` is already gone) and `orphanList` (`h` is not there yet). `B` is never marked and gets freed while `main` still reaches it through `P`.

## Suggested fix

Push `h` onto `orphanList` (for non-`mainHeap` threads) *before* calling `removeMember(h)` on each region, and ensure `collectRegion` skips any member heap already on `orphanList` (or tolerates scanning it once via either path) while respecting the existing `r.lock -> orphanLock` lock order.
