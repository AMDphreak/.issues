---
title: Report remaining items when emptying the Recycle Bin fails
repository: gelenmedya/rustyfiles
pull_number: 5167
url: https://github.com/gelenmedya/rustyfiles/pull/5167
submitted: 2026-12-22
status: submitted
media: none
---

**What was wrong** (Fixes #5160)

Clicking **Empty Recycle Bin** in RustyFiles silently finished and left the same items in the list when Windows refused to delete them quietly (for example, OneDrive Cloud Files placeholder directories with `ReparseTag = 0x9000201A` and `size = 0` in their `$I*` records, where Windows Disk Cleanup shows `Recycle Bin 0 bytes`).

`rf_win::recycle::empty(false)` called `SHEmptyRecycleBinW` with no owner `HWND` (`None`), and `RecycleView::empty_bin` did not verify the remaining item count, log failures, or report anything in the Recycle Bin command bar's status line.

**What this changes**

- `crates/rf-core/src/recycle_bin.rs`:
  - Adds `EmptyBackend`, `EmptyReport` (`before`, `deleted`, `left`, `error`, `unknown`, `all_done()`), and `empty_through(backend)`.
  - Adds unit tests (`empty_through_verifies_remaining_items_and_errors`) covering clean empty, silent failure (89 remaining with `Ok(())`), partial empty, error + remaining, already empty (`empty()` skipped), and pre/post count failures.
- `crates/rf-win/src/fileops.rs`:
  - Extracts `pub(crate) fn dialog_owner() -> Option<HWND>` from `new_op` so `SHEmptyRecycleBinW` can reuse the same dialog owner window.
- `crates/rf-win/src/recycle.rs`:
  - Passes `crate::fileops::dialog_owner()` instead of `None` to `SHEmptyRecycleBinW`.
  - Adds `empty_verified(confirm: bool) -> EmptyReport` backed by `info()` and `empty(confirm)`.
- `crates/rf-app/src/recycle_text.rs`:
  - Adds `empty_status(&EmptyReport) -> Option<(String, bool)>` (returns `None` when emptied cleanly so normal empties stay quiet; reports remaining/deleted counts, errors, or unknown outcome otherwise).
  - Adds unit test `empty_status_reports_stuck_partial_error_and_unknown_outcomes`.
- `crates/rf-app/src/i18n_en.rs`:
  - Adds English pairs for `"Geri Dönüşüm Kutusu boşaltıldı mı doğrulanamadı"` and `"Geri Dönüşüm Kutusu boşaltılamadı"` (maintainers are welcome to refine the Turkish wording).
- `crates/rf-app/src/recycle_view.rs`:
  - Updates `empty_bin` to call `empty_verified(false)` off the UI thread, log a warning when `!report.all_done()`, and set `v.status = recycle_text::empty_status(&report)` (already rendered in `workspace.rs` next to the item count).

Note: this PR intentionally does **not** touch `delete_by_keys` (avoiding overlap with open PR #4999) and does **not** try to bypass `cldflt` / cloud reparse points directly.

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- `cargo test -p rf-core --lib recycle_bin`: `30 passed; 0 failed` (including `empty_through_verifies_remaining_items_and_errors`).
- `cargo test -p rf-app --lib recycle_text`: `4 passed; 0 failed` (including `empty_status_reports_stuck_partial_error_and_unknown_outcomes`).
- `cargo check -p rf-win -p rf-app -p rf-dialog`: succeeded with 0 new warnings in touched files.

**What I did not try**

- Did not run **Empty Recycle Bin** interactively against the user's real Recycle Bin (which contains the 89 OneDrive placeholder folders).
