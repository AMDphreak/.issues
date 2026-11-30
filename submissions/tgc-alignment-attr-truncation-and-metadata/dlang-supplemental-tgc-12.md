---
title: "BlkAttr.ALIGNMENT_* bits truncated by A_MASK and setupMetadata trusts allocPad over info.size"
repository: dlang-supplemental/tgc
issue_number: 12
url: https://github.com/dlang-supplemental/tgc/issues/12
submitted: 2026-11-30
status: submitted
media: none
---

`Pool.attr` stores only the low 6 bits of `BlkAttr` (`A_MASK = 0x3F`), which silently drops `BlkAttr.ALIGNMENT_*` bits on DMD 2.114+. In addition, `setupMetadata` computes the usable slice length from `block.length - padding` using `padding` computed from the requested `size` before `allocBlock` may bump `needed` up to `alignment`, risking a tier mismatch with `blockmeta`.

## Affected code

- `source/core/internal/gc/impl/tgc/pool.d`:
  - `A_ALLOC` / `A_MASK` (lines 68–69)
- `source/core/internal/gc/impl/tgc/gc.d`:
  - `blockAlignment()` (lines 127–138)
  - `setupMetadata()` (lines 378–394)
  - `allocObject()` (lines 1552–1569)
  - `allocBlock()` (lines 1662–1674, 1685)
  - `allocLarge()` (line 1832)

## Root causes

1. **Alignment attribute truncation:** On DMD 2.114+, `BlkAttr.ALIGNMENT_MASK` occupies bits above `0x3F`. Because `pool.attr` is a `ubyte` masked with `A_MASK = 0x3F`, `ALIGNMENT_*` bits are discarded on every allocation:
   - `GC.getAttr(p)` and `GC.query(p).attr` always report `0` for alignment bits.
   - `GC.realloc(p, newSize, 0)` (which inherits attributes from `b.attr & A_MASK`) loses the block's alignment if the block moves.
2. **`setupMetadata` usable length vs `block.length` tier:** `allocPad(size, alignment, bits)` is computed before `allocBlock` may bump `needed = al` (lines 1671–1672). If `bsz` ends up in a larger `blockmeta` tier (`<= 256` -> `512..2048` -> `>= 4096`) than `padding` assumed, `block.length - padding` exceeds the actual usable capacity and `allocObject`'s tail `memset` can overwrite array length metadata or write past the end of the block.

## Suggested fix

- Widen `pool.attr` (e.g., `ushort*` when `BlkAttr.ALIGNMENT_MASK` exists, or store alignment bits alongside the low 6 attribute bits) so `getAttr`, `query`, and `realloc` preserve `BlkAttr.ALIGNMENT_*`.
- In `setupMetadata` for `BlkAttr.APPENDABLE`, derive the returned slice length from `bm.__arrayAllocCapacity(info)` instead of `block.length - padding`.
