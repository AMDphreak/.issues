---
title: Empty Recycle Bin silently does nothing when items (e.g. OneDrive cloud placeholder folders) fail to delete
repository: gelenmedya/rustyfiles
issue_number: 5160
url: https://github.com/gelenmedya/rustyfiles/issues/5160
submitted: 2026-12-22
status: submitted
media: raw_github
---

Clicking **Empty Recycle Bin** in RustyFiles silently finishes and leaves the same 89 items in the list, while Windows Disk Cleanup reports `Recycle Bin 0 bytes`. The items turn out to be OneDrive cloud placeholder folders whose recorded size is `0 bytes`, and Windows refuses to delete them silently without returning an error from `SHEmptyRecycleBinW` or `IFileOperation::PerformOperations`.

## Screenshots

![RustyFiles Recycle Bin showing 89 items and 0 bytes](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-recycle-bin-empty-stuck/recycle-bin-89-items-0-bytes.png)

![Windows Disk Cleanup for Win11 (C:) showing Recycle Bin 0 bytes](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-recycle-bin-empty-stuck/windows-disk-cleanup-0-bytes.png)

## What is actually in the Recycle Bin

Checking `C:\$Recycle.Bin\S-1-5-21-3108003625-702113478-1153673275-1001` and the Windows Shell APIs on this machine:

- Both RustyFiles and Windows agree on the count and size: `SHQueryRecycleBinW("C:\\")` returns `hr=0, size=0, numItems=89`, and `Shell.Application.NameSpace(10)` lists 89 items.
- Disk Cleanup shows `Recycle Bin 0 bytes` because it displays `i64Size`, not `i64NumItems`.
- All 89 `$R*` folders are OneDrive Cloud Files placeholder directories (`Attributes = 0x80410` = `DIRECTORY | REPARSE_POINT | PINNED`, `ReparseTag = 0x9000201A` = `IO_REPARSE_TAG_CLOUD_2`, `CfPlaceholderState = 0x1`). Their `$I*` records store `size = 0` (for example `$I0IWZTX.Configure` for `C:\Users\rjamd\OneDrive\Documents\PowerShell\Modules\Microsoft.PowerToys.Configure`).
- There are also 308 orphaned `$I*` files on `C:`.

## Logs and probe results

From `rustyfiles.log` when trying to delete all 89 selected items:

```text
WARN rf_app::recycle_view] recycle bin: 310 invalid pairs, 0 read errors
WARN rf_app::recycle_view] recycle delete: requested 89, deleted 0, left 89, collateral 0, error Some("the deletion was cancelled")
```

Probing a single item (`$R0IWZTX.Configure`) directly on an STA thread with `IFileOperation` and an `IFileOperationProgressSink`:

- Both `SHCreateItemFromParsingName` + `DeleteItem` and `FOLDERID_RecycleBinFolder` + `ParseDisplayName` + `SHCreateShellItemArray` + `DeleteItems` behave identically.
- Tested with `FOF_SILENT | FOF_NOCONFIRMATION | FOF_NOERRORUI` (`0x0414`) and with `FOFX_EARLYFAILURE` (`0x00100414`).
- `StartOperations` runs, `PreDeleteItem` and `PostDeleteItem` are **never called**, `FinishOperations` reports `hr=0x00000000`, `PerformOperations` returns `0x00000000`, `GetAnyOperationsAborted` returns `aborted=True`, and the folder still exists afterwards.

## Bugs in RustyFiles

1. `rf_win::recycle::empty(false)` (`crates/rf-win/src/recycle.rs`) calls `SHEmptyRecycleBinW(None, PCWSTR::null(), SHERB_NOCONFIRMATION | SHERB_NOPROGRESSUI | SHERB_NOSOUND)` with no owner `HWND` (`None` instead of the app's dialog owner window).
2. `RecycleView::empty_bin` (`crates/rf-app/src/recycle_view.rs`) calls `empty(false)` with no before/after count verification, no warning log, and no status message when items remain. Because `SHEmptyRecycleBinW` returns `S_OK`, the UI simply reloads and shows the exact same 89 items with no explanation.

## Related issues

- #4819 (permanent delete failing on protected folders where elevation is needed)
- #3183 (invalid pairs reported in Recycle Bin log on exFAT)

## Environment

- RustyFiles: 1.3.3 (confirmed on `main` commit `ff1ba072`)
- OS: Windows 11 Build 26300
