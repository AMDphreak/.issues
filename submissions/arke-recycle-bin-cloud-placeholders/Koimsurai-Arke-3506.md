---
title: "Recycle Bin: detect and explain stuck OneDrive/Cloud Files placeholders (0 bytes in Disk Cleanup) before direct purge"
repository: Koimsurai/Arke
issue_number: 3506
url: https://github.com/Koimsurai/Arke/issues/3506
submitted: 2026-12-31
status: submitted
media: none
---

When OneDrive Cloud Files placeholder folders get trapped in `C:\$Recycle.Bin\<SID>`, Windows Disk Cleanup reports `0 bytes` and Windows Shell (`SHEmptyRecycleBinW` / `IFileOperation`) silently refuses to delete them. Arke's Recycle Bin accurately lists those real `$I`/`$R` entries, which can confuse users into thinking Arke is showing ghost items when Windows claims the bin is empty.

## What was observed on disk

On a Windows 11 machine (Build 26300.10253, OneDrive 26.218.1108.0006), 89 directories inside `C:\$Recycle.Bin\<SID>\$R*` remain stuck:

- `Attributes = 0x80410` (`DIRECTORY | REPARSE_POINT | PINNED`)
- `ReparseTag = 0x9000201A` (`IO_REPARSE_TAG_CLOUD_2`)
- Descendants: 6,114 total entries (`offline(0x1000) = 0`, `recallOnDataAccess(0x400000) = 0`)
- Matching `$I*` records store `size = 0` (so Disk Cleanup shows `Recycle Bin: 0 bytes` even though `SHQueryRecycleBinW` reports `numItems = 89` for those entries, plus normal items deleted later).
- `CfGetSyncRootInfoByPath` returns `0x80070186` (`ERROR_CLOUD_FILE_NOT_UNDER_SYNC_ROOT`).
- `SHEmptyRecycleBinW` returns `S_OK` while leaving all 89 folders behind; `IFileOperation::PerformOperations` returns `S_OK` with `GetAnyOperationsAborted() == TRUE` without calling `PreDeleteItem` or `PostDeleteItem`.
- Non-elevated `CreateFileW` with `DELETE` access succeeds on both the folders and their children.

Note: there were also 309 orphaned `$I*` metadata files on `C:` (no matching `$R*`).

## Where this connects in Arke

Per `CONTRIBUTING.md`, I am filing this issue instead of opening a PR.

- `crates/platform/src/windows/recycle.rs` (`list_bin`): faithfully reads `$I`/`$R` records from `$Recycle.Bin`, so users see these real stuck items even when Windows Disk Cleanup reports `0 bytes`.
- `crates/platform/src/windows/purge.rs` (`purge_bin`, `remove_tree`, `list_dir`): already uses direct bottom-up Win32 deletion rather than `SHEmptyRecycleBinW`, which avoids the silent Shell abort. Two things would make this repeatable and transparent for users:
  1. **Detect and explain before deleting** (`crates/app/src/recycle_bin.rs`): detect detached Cloud Files placeholder entries directly inside `$Recycle.Bin` (`FILE_ATTRIBUTE_REPARSE_POINT` with `tag & !0x0000_F000 == 0x9000_001A` where `CfGetSyncRootInfoByPath` does not report a sync root). Show a clear warning dialog explaining *what was noticed* (why Windows Disk Cleanup shows 0 bytes and why Windows Shell skips them) and *what Arke is about to do* (permanently remove only those `$R*`/`$I*` entries directly from `$Recycle.Bin` without following links or touching the live cloud folder), defaulting focus to **Cancel**.
  2. **Cloud/reparse fallback in `purge_bin`** (`crates/platform/src/windows/purge.rs`): if removing a verified detached `$R*` cloud placeholder inside `$Recycle.Bin` fails with a cloud/reparse Win32 error (`380..=400`, `1920`, `4392`, `4394`), strip the reparse tag via `DeviceIoControl(FSCTL_DELETE_REPARSE_POINT)` (opened with `FILE_FLAG_BACKUP_SEMANTICS | FILE_FLAG_OPEN_REPARSE_POINT`, 8-byte `REPARSE_DATA_BUFFER` header with `ReparseDataLength = 0`) only after explicit user confirmation, then retry removal once. Only remove the paired `$I*` record after the `$R*` entry is confirmed gone.

## Environment

- Windows 11 Build 26300.10253
- OneDrive 26.218.1108.0006
- Arke installed (`Koimsurai.Arke`)
