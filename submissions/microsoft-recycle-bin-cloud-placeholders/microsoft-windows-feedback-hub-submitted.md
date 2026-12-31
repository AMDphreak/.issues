---
title: "Emptying Recycle Bin silently leaves detached OneDrive Cloud Files placeholder folders (0 bytes in Disk Cleanup)"
repository: microsoft/windows-feedback-hub
issue_number: AA14snbj
url: https://aka.ms/AA14snbj
submitted: 2026-12-31
status: submitted
media: attach
category: "Files Folders and Online Storage -> Copy, delete, and rename"
---

Submitted via Windows Feedback Hub (`2.2610.301.0`) using the reusable UIA CLI (`%LOCALAPPDATA%\AgentWorkspace\utilities\feedback-hub\feedback-hub.ps1`).

- **Short Link:** https://aka.ms/AA14snbj
- **Category:** Files Folders and Online Storage → Copy, delete, and rename
- **Optional content samples / extra logs:** No, don't share
- **Public sharing checkbox:** Unchecked (default)
- **Attached screenshots (verified in Feedback Hub before submit):**
  - `recycle-bin-89-items-0-bytes.png`
  - `windows-disk-cleanup-0-bytes.png`
- **Confirmation:** `Feedback submitted — Thanks for sharing your feedback`

## Body submitted

Windows leaves detached OneDrive Cloud Files placeholder folders inside `$Recycle.Bin` that neither `SHEmptyRecycleBinW` nor `IFileOperation` will delete, while both APIs return `S_OK` and Disk Cleanup displays `Recycle Bin: 0 bytes`. The folders are real `$R*`/`$I*` entries on disk (`IO_REPARSE_TAG_CLOUD_2`), so Windows appears empty while third-party file managers accurately report 80+ items remaining.

### Environment

- Windows 11 (26H2), OS Build 26300.10253
- OneDrive 26.218.1108.0006
- Drive: `C:` (NTFS)

### What happens

1. Folders previously synced by OneDrive (for example `Microsoft.PowerToys.Configure` and old `node_modules\.pnpm\...` directories under `OneDrive\Documents\code\...`) end up in `C:\$Recycle.Bin\<SID>\$R*`.
2. Each of the 89 stuck `$R*` folders has:
   - `Attributes = 0x80410` (`FILE_ATTRIBUTE_DIRECTORY | FILE_ATTRIBUTE_REPARSE_POINT | FILE_ATTRIBUTE_PINNED`)
   - `ReparseTag = 0x9000201A` (`IO_REPARSE_TAG_CLOUD_2`)
   - Descendants: 6,114 total entries; `FILE_ATTRIBUTE_OFFLINE (0x1000) = 0`, `FILE_ATTRIBUTE_RECALL_ON_DATA_ACCESS (0x400000) = 0`
   - Matching `$I*` record reports `size = 0`
   - `CfGetSyncRootInfoByPath` returns `0x80070186` (`ERROR_CLOUD_FILE_NOT_UNDER_SYNC_ROOT`)
3. There are also 309 orphaned `$I*` metadata files on `C:` (no matching `$R*`).
4. `SHQueryRecycleBinW("C:\\")` reports the real `i64NumItems` count (89 for the placeholder folders, plus normal deleted items when present), while `i64Size` is `0` for the 89 placeholder folders.
5. Windows Disk Cleanup (`cleanmgr.exe`) displays `Recycle Bin: 0 bytes` because it only shows `i64Size` and ignores `i64NumItems`.
6. Calling `SHEmptyRecycleBinW` returns `S_OK` while silently leaving all 89 folders behind.
7. Calling `IFileOperation::PerformOperations` (both `SHCreateItemFromParsingName` + `DeleteItem` and `FOLDERID_RecycleBinFolder` + `ParseDisplayName` + `SHCreateShellItemArray` + `DeleteItems`, tested with `0x0414` and `FOFX_EARLYFAILURE` `0x00100414`) returns `S_OK` with `GetAnyOperationsAborted() == TRUE`, and `PreDeleteItem` / `PostDeleteItem` are never called.
8. Non-elevated `CreateFileW` with `DELETE` (`0x00010000`) access succeeds on both the folders and their children (both with and without `FILE_FLAG_OPEN_REPARSE_POINT`).

### Sample stuck entries

- `C:\$Recycle.Bin\<SID>\$R0IWZTX.Configure` -> original path `...\OneDrive\Documents\PowerShell\Modules\Microsoft.PowerToys.Configure` (`orig_size = 0`)
- `C:\$Recycle.Bin\<SID>\$R12DHW7` -> original path `...\OneDrive\Documents\code\tyler\ftn-site-vercel\node_modules\.pnpm\next@15.2.1_...\react-server-dom-turbopack` (`orig_size = 0`)
- `C:\$Recycle.Bin\<SID>\$R1L2Q8N` -> original path `...\OneDrive\Documents\code\tyler\ftn-site-vercel\node_modules\.pnpm\maplibre-gl@4.7.1\node_modules\maplibre-gl\src` (`orig_size = 0`)

### Expected behavior

1. `SHEmptyRecycleBinW` and `IFileOperation` should either cleanly delete detached `IO_REPARSE_TAG_CLOUD_*` placeholder folders in `$Recycle.Bin` (when `CfGetSyncRootInfoByPath` confirms they are not under an active sync root) or return a clear non-`S_OK` error explaining why the items could not be removed.
2. Windows Disk Cleanup should not display `Recycle Bin: 0 bytes` / empty when `SHQueryRecycleBinW` reports `i64NumItems > 0` (e.g., show item count alongside size when items remain).
3. Windows should clean up orphaned `$I*` records whose `$R*` counterpart no longer exists during Recycle Bin empty operations.
