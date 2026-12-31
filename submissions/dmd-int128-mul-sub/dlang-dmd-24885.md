---
title: "druntime: use 3x64-bit mul and direct-borrow sub in core.int128"
repository: dlang/dmd
pull_number: 24885
url: https://github.com/dlang/dmd/pull/24885
submitted: 2026-12-31
status: submitted
media: none
---

## Summary
Hi! On 64-bit targets with fast 64×64→128-bit multiplication, `core.int128.mul(Cent, Cent)` was still doing ten 32-bit partial products, and `sub(Cent, Cent)` wasn't using a direct borrow sequence.

This PR updates `druntime/src/core/int128.d` with two small, self-contained improvements:

- Use a 3× 64-bit multiply fast path for `mul(Cent, Cent)` under `GNU_OR_LDC_X86_64` and `D_InlineAsm_X86_64`.
- Simplify `sub(Cent, Cent)` to subtract directly with borrow (`c1.hi - c2.hi - (c1.lo < c2.lo)`).
- Add BigEndian-safe unittests using named `Cent(lo:, hi:)` initialization.

### Measured results (same compiler: DMD v2.114.0, `-O -release -inline`, Windows x86_64 `znver3`, 3-run medians)
- `mul(Cent, Cent)` (5M iterations, `upstream/master` vs this PR): `50.31 ms → 45.69 ms` (**1.10× faster**, bit-exact).
- `sub(Cent, Cent)` (5M iterations, `upstream/master` vs this PR): `9.51 ms → 6.46 ms` (**1.47× faster**, bit-exact).

### How to test
- `dmd -O -unittest -main -I druntime/src druntime/src/core/int128.d` (passes on both DMD and LDC).

Happy to adjust naming, initializer style, or split `mul`/`sub` if you prefer smaller diffs!
