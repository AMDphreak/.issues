---
title: "codegen: skip target-machine attributes on LLVM intrinsic declarations"
repository: ldc-developers/ldc
pull_number: 5352
url: https://github.com/ldc-developers/ldc/pull/5352
submitted: 2026-12-31
status: submitted
media: none
---

## Summary
Hi! `DtoDeclareFunction` currently calls `applyTargetMachineAttributes(*func, *gTargetMachine)` even when `func->isIntrinsic()` is true. That stamps module-default attributes like `"target-cpu"`, `"target-features"`, `"frame-pointer"`, and `"unsafe-fp-math"` onto bodyless LLVM intrinsic declarations (for example, `declare i64 @llvm.x86.sse42.crc32.64.64(...)`), where those attributes belong on caller functions instead.

This small PR skips `applyTargetMachineAttributes` on LLVM intrinsics:

- Guards `applyTargetMachineAttributes(*func, *gTargetMachine)` with `if (!func->isIntrinsic())` in `gen/functions.cpp`.
- Adds `tests/codegen/attr_target_intrinsic_x86.d` verifying that `@target("crc32")` carries `+crc32` on the caller while the `@llvm.x86.sse42.crc32.64.64` declaration has no `"target-"` attributes (and compiles cleanly to an object file).

### Verified IR before/after (`-O2 -mtriple=x86_64-linux-gnu -mcpu=x86-64`)
- Before (LDC 1.42, LLVM 21.1.8): `attributes #1 = { ... "target-cpu"="x86-64" "target-features"="+cx16" }`
- After: `attributes #1 = { mustprogress nocallback nofree nosync nounwind willreturn memory(none) }`

*(Side note discovered while testing: on LLVM 21, `@target("sse4.2")` alone does not imply `+crc32` for `@llvm.x86.sse42.crc32.64.64` in `gen/uda.cpp`; I kept this PR strictly scoped to intrinsic attributes and used `@target("crc32")` in the test.)*

### How to test
- Run `tests/codegen/attr_target_intrinsic_x86.d` via `lit` (or `%ldc -O2 -c -mtriple=x86_64-linux-gnu -mcpu=x86-64 -output-ll` + `-of=%t.o`).

Happy to tweak the comment or test checks if you prefer a different phrasing!
