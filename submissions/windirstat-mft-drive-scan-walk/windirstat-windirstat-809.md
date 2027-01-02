---
title: Elevated NTFS drive scans still walk each folder after the MFT is loaded
repository: windirstat/windirstat
issue_number: 809
url: https://github.com/windirstat/windirstat/issues/809
submitted: 2027-01-02
status: submitted
media: none
---

WinDirStat 2.10.9 already reads the NTFS master file table for an elevated drive scan, then still walks the tree one folder at a time. After that load, every directory is queued, looked up in the in-memory index, and handed back, so a large drive still pays a per-folder round trip even though the names and sizes are already in memory.

### What happens

On an elevated local NTFS drive scan with fast scan enabled:

1. `CItem::ScanItems` calls `FinderNtfsContext::LoadRoot` and parses `$MFT`.
2. The worker then enumerates the drive, and later each subdirectory, through `FinderNtfs::FindFile`.
3. Each of those folders is a separate queue item. Idle workers only pick up work after a directory has been listed and its children pushed.

The MFT load is the expensive part that fast scan is meant to avoid repeating. The remaining walk still treats the index as a faster `FindFirstFile`, not as the tree itself.

This is a performance gap on the current scan path. Sizes and names can still be correct. It is separate from closed #482 (`$MFT::$Bitmap` skip) and from closed #799 (the pause before the progress bar while the MFT is read).

### Expected

After an elevated drive MFT load succeeds, WinDirStat can build that drive tree from the in-memory index and hand unfinished subtrees to idle workers. Directory enumeration should stay the fallback when `$MFT` cannot be opened, and a folder scan root should keep using the directory enumerator so a small elevated folder scan does not load the whole volume MFT.

Filters, followed and unfollowed reparse points, WSL disk replacement, pause and cancel, hardlink file-reference numbers, and incomplete-scan markers should keep working.

### Environment

- WinDirStat 2.10.9 (`ed4d96b6` on `master`)
- Windows 11
- Local NTFS volume, elevated fast scan

I have a two-part patch: first share an immutable NTFS volume index across workers, then materialize the elevated drive tree from that index. Happy to adjust the split if a smaller first step is easier to review.
