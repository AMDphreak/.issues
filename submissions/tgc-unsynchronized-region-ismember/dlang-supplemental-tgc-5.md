---
title: "_d_tgc_region_detach and _d_tgc_region_leave call r.isMember without r.lock"
repository: dlang-supplemental/tgc
issue_number: 5
url: https://github.com/dlang-supplemental/tgc/issues/5
submitted: 2026-11-30
status: submitted
media: none
---

`_d_tgc_region_detach` and `_d_tgc_region_leave` call `r.isMember(h)` without acquiring `r.lock`, racing with concurrent `addMember` and `removeMember` calls from other threads. If another thread grows `r.members`, `OsVec.grow` unmaps the old backing buffer while `isMember` is iterating it, risking a segfault or missed membership check.

## Affected code

- `source/core/internal/gc/impl/tgc/gc.d`:
  - `Region.isMember()` (lines 507–513)
  - `_d_tgc_region_detach()` (lines 2331–2339)
  - `_d_tgc_region_leave()` (lines 2399–2410)

## Root cause

- `_d_tgc_region_is_attached` (line 2348) and `_d_tgc_region_malloc` (line 2372) properly acquire `r.lock` before calling `r.isMember(h)`.
- `_d_tgc_region_detach` (line 2335) and `_d_tgc_region_leave` (line 2409) call `r.isMember(h)` with no lock held.
- `Region.addMember` can reallocate and `osFree` `r.members.ptr` via `OsVec.grow`, and `Region.removeMember` swap-removes elements in place.

## Suggested fix

Check membership against the calling thread's own `h.regions` vector (which is thread-local and requires no lock), or acquire `r.lock` around `r.isMember(h)`. For `_d_tgc_region_detach`, `leaveRegion(h, r)` can simply return the `bool` already returned by `r.removeMember(h)` under `r.lock`.
