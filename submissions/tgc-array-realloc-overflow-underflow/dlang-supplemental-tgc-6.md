---
title: "Integer underflow/overflow in expandArrayUsed, resizeInPlace, roundUpPages, and missing null checks in realloc"
repository: dlang-supplemental/tgc
issue_number: 6
url: https://github.com/dlang-supplemental/tgc/issues/6
submitted: 2026-11-30
status: submitted
media: none
---

There are several integer underflow/overflow and null-dereference bugs in array expansion, in-place resizing, page rounding, and `realloc`. In the worst cases, appending to a non-tail slice of a large array silently bloats the block by extra pages, and huge `GC.realloc` sizes corrupt pool metadata and crash in `memset` or `memcpy`.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `ThreadGC.realloc()` (lines 759–761, 781–782, 801–802)
  - `ThreadGC.expandArrayUsed()` (lines 1097–1111)
  - `ThreadGC.reserveArrayCapacity()` (line 1126)
  - `ThreadGC.shrinkArrayUsed()` (line 1161)
  - `ThreadGC.resizeInPlace()` (lines 1591–1612)
  - `ThreadGC.extendIn()` (lines 1630–1631)
- `source/core/internal/gc/impl/tgc/pool.d`:
  - `roundUpPages()` (lines 71–75)

## Root causes

1. **`expandArrayUsed` underflow on large non-tail slices:** When `setArrayUsed` returns `false` on a large block (`info.size >= PAGESIZE`) because `existingUsed != blockUsed` (e.g., `auto c = new int[](2000); auto d = c[0 .. 1900]; d ~= 42;`), `newUsed <= info.size - largePad(info.base)`, so `const need = newUsed - (info.size - largePad(info.base))` underflows `size_t`. When `newUsed` is within 4095 bytes of capacity, `roundUpPages(need)` wraps to `0` (`minPages = 0`) while `need + (newUsed >> 1)` wraps to a small positive number (`maxPages >= 1`), causing `extendBase` / `growInPlace` to actually extend the block by extra pages and `memset` them before `setArrayUsed` fails anyway.
2. **`resizeInPlace` wrap-to-zero corruption:** `roundUpPages(size)` wraps to `0` for `size > size_t.max - 4095`, producing `want = 0 <= have`. `resizeInPlace` then frees every page of the large block (`kind = PG_FREE`, `info[pg] = 0`), writes `A_ALLOC` onto the freed head page, and calls `memset(p + size, 0, 0 - size)` — corrupting memory and crashing.
3. **Missing null check after `malloc` / `allocObject` in `realloc`:** `allocObject` returns `null` on `addu(size, padding, overflow)` overflow (line 1559), but lines 760, 782, and 802 immediately pass `np` to `memcpy(np, p, ...)` without checking `if (!np) return null;`.
4. **Negative slice offset on `LARGEPREFIX` pointers:** In `expandArrayUsed`, `reserveArrayCapacity`, and `shrinkArrayUsed`, if `slice.ptr < __arrayStart(info)` (interior pointer into the 16-byte header of a large appendable block), `slice.ptr - __arrayStart(info)` is negative and wraps when added to `size_t`.

## Suggested fix

- In `expandArrayUsed`, return `false` immediately if `newUsed <= info.size - largePad(info.base)` (or check `existingUsed != blockUsed` before attempting extension), and check overflow on `need + (newUsed >> 1)`.
- Guard `roundUpPages` callers (`resizeInPlace`, `extendIn`, `reserve`) against `size > size_t.max - (PAGESIZE - 1)` (and `want > uint.max`).
- Check `if (np is null) return null;` in all three `realloc` paths before `memcpy`.
- Return `false` / `0` if `slice.ptr < __arrayStart(info)` in the array metadata methods.
