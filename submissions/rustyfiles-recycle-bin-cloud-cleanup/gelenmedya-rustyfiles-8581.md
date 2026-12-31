---
title: "Offer direct removal with explanation when Windows leaves cloud placeholders in the Recycle Bin"
repository: gelenmedya/rustyfiles
pull_number: 8581
url: https://github.com/gelenmedya/rustyfiles/pull/8581
submitted: 2026-12-31
status: submitted
media: none
---

## Summary

Hi! Following up on #5160 (fixed in #5167 so silent failures are reported instead of ignored): when OneDrive Cloud Files placeholder folders get trapped inside `C:\$Recycle.Bin\<SID>` with `IO_REPARSE_TAG_CLOUD_2` (`0x9000201A`) and `size = 0` in their `$I*` records, Windows Shell (`SHEmptyRecycleBinW` / `IFileOperation`) silently skips them while returning `S_OK`, and Windows Disk Cleanup shows `0 bytes`.

This PR adds a **user-confirmed, repeatable direct cleanup workaround** with a clear warning and explanation dialog whenever items remain after emptying or permanently deleting from the Recycle Bin:

- `crates/rf-core/src/recycle_bin.rs`: adds `StuckCloudItem`, `CloudCleanupReport`, `CloudCleanupBackend`, and `cleanup_cloud_through` (case-insensitive deduplication, preserves original path spelling, continues past individual errors) with unit tests.
- `crates/rf-win/src/recycle.rs`:
  - Adds read-only `find_stuck_cloud_items(only_keys)` checking `$R*` entries directly inside `user_dirs()` that carry a Cloud Files reparse tag (`0x9000_X01A`) **and** are confirmed not under a sync root via `CfGetSyncRootInfoByPath` (returns `0x80070186` `ERROR_CLOUD_FILE_NOT_UNDER_SYNC_ROOT` on detached bin placeholders).
  - Adds `remove_stuck_cloud_items(paths)` (guarded by `BinWork::wait()` and re-checking `is_detached_cloud_placeholder` per item before touching disk) with an iterative bottom-up `remove_detached_tree` helper using verbatim `\\?\` paths:
    - Never follows junctions, symlinks, or non-cloud reparse points (removes only the link itself).
    - Clears read-only attributes on `PermissionDenied`.
    - Only when removal fails on a cloud-tagged item with a cloud/reparse Win32 error (`380..=400 | 1920 | 4392 | 4394`), strips the reparse tag with `DeviceIoControl(FSCTL_DELETE_REPARSE_POINT)` (8-byte `REPARSE_DATA_BUFFER` header, zero data length) and retries once.
    - Removes the paired `$I*` record **only after** the `$R*` entry is confirmed `NotFound`.
    - Refreshes the shell Recycle Bin icon state via `fastrecycle::notify_bin()` when items were removed.
- `crates/rf-app/src/recycle_text.rs` & `crates/rf-app/src/i18n_en.rs`: adds warning/explanation copy describing *what was noticed* (count, up to 3 sample names + `(+N)`, why Windows Shell skips them and Disk Cleanup may show 0 bytes) and *what rustyfiles is about to do* (bypass Windows Shell, delete only those confirmed `$Recycle.Bin` entries and records directly from disk without following links or touching live cloud folders, irreversible), plus status text and English translations.
- `crates/rf-app/src/recycle_view.rs`: after `empty_verified` or `delete_verified` leaves items behind (`report.left > 0`), runs `find_stuck_cloud_items` off the UI thread (`#[cfg(windows)]`). When detached cloud placeholders are found and no other dialog is open, shows `prompt::pick_rich_with_default` with **Cancel** as the default button so pressing Enter cannot accidentally confirm direct removal.

### Tradeoffs / safety notes

- Never deletes anything directly from `$Recycle.Bin` automatically — direct removal only runs after the user explicitly clicks **Remove directly** in the warning dialog.
- Non-Windows builds stay untouched (`#[cfg(windows)]` gates the cloud-placeholder scan/cleanup calls in `recycle_view.rs`).
- Maintainers are welcome to refine the Turkish wording in `recycle_text.rs` / `i18n_en.rs`.

Related: #5160, #5167

## How to try it

1. Have detached OneDrive / Cloud Files placeholder folders stuck in `$Recycle.Bin\<SID>` (e.g. `Attributes = 0x80410`, `ReparseTag = 0x9000201A`, `CfGetSyncRootInfoByPath` returning `0x80070186`).
2. Click **Empty Recycle Bin** (or select those items and click **Delete permanently**).
3. After Windows Shell finishes with items remaining, rustyfiles displays the warning dialog explaining what was noticed (with up to 3 example item names) and what direct removal will do, with **Cancel** focused by default.
4. Click **Remove directly** to remove only those confirmed detached `$Recycle.Bin` entries and their `$I*` records, then reload the Recycle Bin list.

## Verification

- Windows 11 Build 26300 (`CI=true`), all tests run strictly in isolated temp directories (never touching the real Recycle Bin):
  - `cargo test -p rf-core --lib recycle_bin`: `33 passed; 0 failed`
  - `cargo test -p rf-win --lib recycle`: `41 passed; 0 failed; 6 ignored`
  - `cargo test -p rf-app --lib recycle_text`: `5 passed; 0 failed`
  - `cargo test -p rf-i18n --lib no_text_is_listed_twice`: `1 passed; 0 failed`
  - `cargo check -p rf-win -p rf-app`: succeeded (0 warnings in touched files)

## What I did not try

- Did not run **Remove directly** against the user's real `C:\$Recycle.Bin` (left untouched by request).
