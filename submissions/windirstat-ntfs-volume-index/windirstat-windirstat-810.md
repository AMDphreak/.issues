---
title: Share the NTFS volume index across scan workers
repository: windirstat/windirstat
pull_number: 810
url: https://github.com/windirstat/windirstat/pull/810
submitted: 2027-01-02
status: submitted
media: none
---

## Summary

Hi! WinDirStat already loads the NTFS master file table for an elevated drive scan, but the scan context still treats that load as one mutable table that later code has to reset as a whole.

This PR tries to make that index safer to share before any change to how the tree is built:

- Load each volume into an immutable snapshot that workers can read together
- Let a second worker wait for an in-flight load instead of parsing the same MFT again
- Keep the current per-folder `FinderNtfs` walk, including fallback when the MFT cannot be opened
- Replace the old `contextNtfs = {}` reset with `Reset()`, because the context is no longer copyable

This is the first of two review pieces for #809. The second PR builds the elevated drive tree from this snapshot. Folder scans still use the directory enumerator.

Happy to adjust anything that doesn’t fit the project’s taste.

Related: #809

## How to try it

1. Build a Release x64 WinDirStat from this branch.
2. Scan a folder without elevation. Results should match the current directory walk.
3. If you can run elevated, scan a local NTFS drive with fast scan on. The tree should still fill through the existing per-folder NTFS enumerator.

I checked this locally with a Release x64 build, Smoke 6/6, and Filesystem 15/15. Those runs were not elevated, so they cover the fallback path. I could not time an elevated MFT drive scan on this machine.
