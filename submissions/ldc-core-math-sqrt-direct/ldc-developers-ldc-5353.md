---
title: "druntime: emit llvm.sqrt directly in core.math.sqrt"
repository: ldc-developers/ldc
pull_number: 5353
url: https://github.com/ldc-developers/ldc/pull/5353
submitted: 2026-12-31
status: submitted
media: none
---

## Summary
Hi! `core.math.sqrt` in LDC's druntime still wraps `llvm_sqrt(x)` in a pre-LLVM-7 `x < 0 ? nan : llvm_sqrt(x)` guard, and `ldc/intrinsics.di` carries the old LLVM docs comment claiming negative inputs are undefined behavior. Since LLVM 7, `@llvm.sqrt` is defined for IEEE-754 types to match libm `sqrt` values (returning `qNaN` for `x < 0`, preserving `-0.0`, `+inf`, and `qNaN`) without trapping or setting `errno`.

This PR removes the obsolete guard:

- Lowers `core.math.sqrt` directly to `llvm_sqrt` for `float`, `double`, and `real` in `runtime/druntime/src/core/math.d`.
- Updates the `llvm_sqrt` doc comment in `runtime/druntime/src/ldc/intrinsics.di` to match LLVM 7+ semantics.
- Adds a `@safe unittest` in `core/math.d` covering `4.0`, `+0.0`, `-0.0` signbit preservation, `+inf`, `-1.0`, `-inf`, and `NaN` across `float`, `double`, and `real`.
- Adds `tests/codegen/core_math_sqrt_direct.d` checking scalar `float`/`double`/`real` emit `@llvm.sqrt` with no `fcmp`/`select`, and `-O3` loops emit `@llvm.sqrt` directly without `fcmp olt`.

### Measured results (Windows x86_64, `znver3`, `-O3 -release -boundscheck=off -mcpu=native`, 10× 4M elements, uncontended)
- `sqrt_double_4Mx10`: `50.758 ms → 40.984 ms` (**1.24× faster, −19.3%**)
- `sqrt_float_4Mx10`: `33.215 ms → 20.701 ms` (**1.60× faster, −37.7%**)

### Nuance / caveats
- For IEEE-754 types, `@llvm.sqrt` is non-trapping/`memory(none)` so it won't raise `FE_INVALID` (same as the old `x < 0 ? nan` guard).
- PowerPC double-double (`ppc_fp128`) is outside LLVM LangRef's strict IEEE-754 guarantee and lowers to `sqrtl`.
- Under `-ffast-math` / `nnan`, negative inputs become `poison` as expected.

### How to test
- Run `tests/codegen/core_math_sqrt_direct.d` and the `core.math` druntime unittests.

Happy to adjust any wording or test layout if needed!
