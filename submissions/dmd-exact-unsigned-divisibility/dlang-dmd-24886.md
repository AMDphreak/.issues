---
title: "backend: optimize unsigned (u % C) == 0 / != 0 via exact divisibility"
repository: dlang/dmd
pull_number: 24886
url: https://github.com/dlang/dmd/pull/24886
submitted: 2026-12-31
status: submitted
media: none
---

## Summary
Hi! For unsigned remainder checks against a compile-time constant (`(u % C) == 0` / `!= 0`), DMD currently emits the full Granlund–Montgomery quotient-multiply-back-and-subtract sequence instead of the exact divisibility test (`ror(u * inv, tz) <= maxQ`).

This PR adds a `tryExactUnsignedDivisibility` rewrite in the backend:

- Adds exact divisibility coefficient computation in `compiler/src/dmd/backend/divcoeff.d` (handling odd divisors, even divisors via trailing-zero rotation, `tysize`/`tyintegral` guards, and 32-bit masking before `assert(d != 0)`).
- Wires `(u % C) == 0` and `!= 0` in `compiler/src/dmd/backend/cgelem.d` (covering both `OPmod` and `OPmsw(OPremquo)`, guarded by `!e1.Ecount`, `!emod.Ecount`, and `tyuns(e1.Ety)`).
- Guards `if (msz == 8 && tz > 0) return null;` so 64-bit even divisors stay on the existing sequence: during benchmarking (`isDiv12_u64`), DMD's register allocator spilled callee-saved `%rbx` for the 64-bit `maxQ` immediate alongside `rorq $2`, regressing `14.75 ms → 25.47 ms`. Keeping `msz == 4 || tz == 0` captures the clean wins without that regression.
- Adds `compiler/test/runnable/exact_divisibility.d` (`REQUIRED_ARGS: -O`, no `-release` so assertions run) covering edge values, mixed signs, and side-effecting operands.

### Codegen & measured results (Windows x86_64, `znver3`, 3-run medians)
- `isDiv7_u32`: `14 insns → 4 insns` (`imull`, `cmpl`, `setbe`, `retq`).
- `isDiv7_u64` (10M calls): `21.07 ms → 16.12 ms` (**1.31× faster**, `14 → 9 insns`).
- `isDiv12_u64`: unchanged from `master` (guarded out by `msz == 8 && tz > 0`).

### How to test
- `dmd -unittest -main -I compiler/src compiler/src/dmd/backend/divcoeff.d`
- Build DMD and compile/run `compiler/test/runnable/exact_divisibility.d` with `-O`.

Happy to adjust any guards or follow up on 64-bit even divisors once `%rbx` spilling is addressed!
