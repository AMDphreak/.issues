---
title: "backend/x86: emit two-operand IMUL for 32/64-bit low-half variable multiplies"
repository: dlang/dmd
pull_number: 24887
url: https://github.com/dlang/dmd/pull/24887
submitted: 2026-12-31
status: submitted
media: none
---

## Summary
Hi! On x86/x86-64, when multiplying two 32- or 64-bit integers and only the low half of the result is needed (and flags aren't required), DMD emits the one-operand `MUL` form, which clobbers `RDX` and often forces extra register shuffling or `push/pop %rbx`.

This PR emits the two-operand `IMUL r1, r2` (`0x0FAF`) encoding for `sz == 4 || sz == 8` when `!(pretregs & mPSW)`:

- Updates `compiler/src/dmd/backend/x86/cod2.d` to use `IMUL r1, r2` with `resreg = pretregs & ALLREGS` for low-half 32/64-bit variable multiplies when flags aren't requested.
- Adds `compiler/test/runnable/u64_imul_low64.d` (`REQUIRED_ARGS: -O`, no `-release`) checking normal values, overflow wrap, side-effecting RHS calls, zero checks, and `CF`/`OF` flag-sensitive `core.checkedint.mulu`/`muls` paths.

### Codegen & measured results (Windows x86_64, `znver3`)
- `mulConst64`: drops `push/pop %rbx` down to 4 instructions (`movq`, `movabsq`, `imulq`, `retq`).
- `mul64(a, b)`: 3 instructions (`movq %rdx, %rax; imulq %rcx, %rax; retq`).
- Tight 20M low-half multiply loop (3-run median): `41.37 ms → 40.78 ms` (within noise — primarily a code-size and register-pressure win by freeing `RDX`).

### How to test
- Build DMD and compile/run `compiler/test/runnable/u64_imul_low64.d` with `-O`.

Happy to adjust any codegen guards or add more flag/register-clobber test cases!
