---
title: "Transient GPU resets (e.g. Windows TDR) permanently latch software compositing for the lifetime of the browser process"
repository: chromium/src (issues.chromium.org)
issue_number: unfiled
url: none
submitted: 2026-12-31
status: blocked
blocked_reason: auth_required
---

This upstream Chromium bug report is drafted, but cannot be filed directly because `issues.chromium.org` requires Ryan's Google account login (and Gerrit CL upload at `chromium-review.googlesource.com` requires Google CLA + auth).

To file: open `https://issues.chromium.org/issues/new` (Component: `Internals>GPU>Internals` / `Internals>Compositing`), paste the title above and `submissions/chromium-gpu-compositing-recovery/issue.md`, then upload branch `gpu-compositing-recovery` from `A:\code\chromium\src` via `git cl upload` once unit tests pass on Windows SDK `10.0.28000.x`.
