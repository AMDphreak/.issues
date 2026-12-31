---
title: "driver: add -fveclib flag wired to TargetLibraryInfoImpl"
repository: ldc-developers/ldc
pull_number: 5354
url: https://github.com/ldc-developers/ldc/pull/5354
submitted: 2026-12-31
status: submitted
media: none
---

## Summary
Hi! LDC doesn't currently expose LLVM's `TargetLibraryInfoImpl::addVectorizableFunctionsFromVecLib` via a CLI flag, so users targeting `libmvec`, `SVML`, `SLEEF`, `Accelerate`, `MASSV`, `ArmPL`, or `AMDLIBM` can't ask LLVM's loop vectorizer to emit vector math calls.

This PR adds `-fveclib=<library>` in `gen/optimizer.cpp`:

- Supports `none` (default), `Accelerate`, `Darwin_libsystem_m`, `libmvec`, `MASSV`, `SVML`, `SLEEF`, `ArmPL`, and `AMDLIBM` (LLVM ≥ 19).
- Uses `LLVM_VERSION_MAJOR` guards for LLVM 18–23 compatibility (`llvm::VectorLibrary` + `llvm/IR/SystemLibraries.h` on ≥ 22, `LIBMVEC` vs `LIBMVEC_X86` on ≥ 21, `AMDLIBM` on ≥ 19).
- Guards the option and lookup with `#ifndef IN_JITRT` and includes `fVecLib` in `outputOptimizationSettings` so `-cache` never serves stale objects across `-fveclib` switches.
- Adds `tests/codegen/fveclib.d` verifying `-O3 -boundscheck=off -mtriple=x86_64-linux-gnu -mcpu=haswell -fveclib=libmvec` matches `call {{.*}}@_ZGVdN4v_exp` (emits `<4 x double> @_ZGVdN4v_exp` in LLVM 21) while `-fveclib=none` emits zero `_ZGVdN4v_exp` references.

### Scope / caveats
- Users must link the chosen vector library explicitly (e.g. `-L-lmvec` / `-L-lamdlibm`).
- Because LDC doesn't currently expose `-fno-math-errno`, this applies to pure LLVM math intrinsics like `llvm_exp` (and not `core.stdc.math.exp`, which may be assumed to set `errno`).
- No cross-triple validation of unsupported library/target pairs is added yet (matching how LLVM's TLI treats unsupported triples as a no-op).

### How to test
- Guarded for LLVM 18–23 (built and verified locally on LLVM 21.1.8, Windows x86_64) and run `tests/codegen/fveclib.d`.

Feedback welcome on naming, help text, or whether you'd also like triple validation!
