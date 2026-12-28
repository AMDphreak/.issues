---
title: Start loads direct exe app icons and retries failed icons on reopen
repository: gelenmedya/rustyfiles
pull_number: 7457
url: https://github.com/gelenmedya/rustyfiles/pull/7457
submitted: 2026-12-28
status: submitted
media: none
---

## Summary
Hi! Non-MSIX apps in the Start menu (such as `DevHome` with id `C:\Users\...\DevHome.exe`, and known-folder entries like `{6D809377-...}\WizTree\WizTree64.exe`) were routed through `IconSource::Packaged(id)` in `start.rs` and fell straight back to `shell:AppsFolder\<id>` on `rf-shell-sta`. When the shell thread stalled or failed for an icon, two things kept those icons missing:

1. `crates/rf-win/src/dock/iconload.rs` never tried direct PE icon extraction from local `.exe` paths for `IconSource::Packaged(id)`.
2. In `crates/rf-app/src/dock/icons.rs`, once an icon hit `MAX_TRIES = 4`, it stayed in `State::Missing` forever across Start close/reopen because `StartView::trim_icons_on_hide` retained all `app:*` entries regardless of state.

This PR fixes both:

- Makes `rf_win::dock::startpins::known_folder_id` `pub(super)` so `iconload.rs` reuses the existing cached `SHGetKnownFolderPath` helper without duplicating it.
- Adds `parse_direct_exe_candidate` / `direct_exe_path` in `crates/rf-win/src/dock/iconload.rs` (skipping remote/UNC paths via `folder_custom::icon_on_another_computer`):
  - For direct local `.exe` ids (e.g. `C:\...\DevHome.exe`), extracts directly via `extract_icon_file(&exe, 0, need)` without waiting on `rf-shell-sta`.
  - For known-folder `{GUID}\...\app.exe` ids, keeps trying the shell first (preserving custom Start-menu shortcut icons) and falls back to `extract_icon_file` if the shell fails.
- Adds `IconCache::forget_missing()` in `crates/rf-app/src/dock/icons.rs` and calls it in `StartView::trim_icons_on_hide` (`crates/rf-app/src/dock/start_home.rs`) so icons that failed during a transient shell hiccup are retried on the next open.

## How it was tested
- Windows 11 (local dev build via `scripts\cargo-guard.cmd`):
  - `scripts\cargo-guard.cmd test -p rf-win dock::iconload` — 21 passed, 0 failed (including 1 new test covering absolute local `.exe`, known-folder `{GUID}\...\app.exe`, UNC rejection, AUMID rejection, and non-`.exe` rejection).
  - `scripts\cargo-guard.cmd test -p rf-app dock::icons` — 15 passed, 0 failed (including 1 new test covering `forget_missing` preserving ready and in-flight entries while retrying exhausted `Missing` entries).
  - `scripts\cargo-guard.cmd test -p rf-app dock::start` — 53 passed, 0 failed.

## Not tested
- Not verified live on a restarted Dock window with `DevHome.exe`.
- Not tested on Windows 10 or ARM64.

## Update notes
Start loads icons directly for local program paths and retries missing icons the next time Start opens.
