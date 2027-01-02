Two review PRs are up for this:

- #810 shares an immutable NTFS volume index across scan workers and keeps the current per-folder walk.
- #811 builds the elevated drive tree from that index. Please review it after #810.

Folder scans still use the directory enumerator, and a failed MFT open still falls back to that walk.
