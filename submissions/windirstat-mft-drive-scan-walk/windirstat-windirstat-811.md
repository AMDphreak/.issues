---
title: Build elevated NTFS drive scans from the MFT index
repository: windirstat/windirstat
pull_number: 811
url: https://github.com/windirstat/windirstat/pull/811
submitted: 2027-01-02
status: submitted
media: none
---

## Summary

Hi! After WinDirStat loads the MFT for an elevated NTFS drive scan, it still queues and lists every folder. The names and sizes are already in memory, so that extra walk is leftover work.

This PR tries to build that drive tree from the loaded index:

- Materialize elevated local NTFS drive scans from the in-memory MFT snapshot
- Hand unfinished subtrees to idle workers instead of waiting for one folder at a time
- Keep folder scan roots on the directory enumerator, so a small elevated folder scan does not load the whole volume MFT
- Keep filters, reparse handling, WSL disk replacement, pause and cancel, hardlink file references, and incomplete-scan markers

Please review this after the volume-index PR. This branch includes that first commit, because the tree walk reads the immutable snapshot.

The idea is the public NTFS layout WinDirStat already parses. No closed-source scanner code is involved.

Happy to adjust anything that doesn’t fit the project’s taste.

Fixes #809

## How to try it

1. Build a Release x64 WinDirStat from this branch.
2. Scan a folder without elevation. It should still use the ordinary directory walk.
3. If you can run elevated, scan a local NTFS drive with fast scan on and compare the tree, filters, and cancel behavior with 2.10.9.

I checked this locally with a Release x64 build, Smoke 6/6, and Filesystem 15/15. Those runs were not elevated. I could not run the elevated MFT path on this machine.
