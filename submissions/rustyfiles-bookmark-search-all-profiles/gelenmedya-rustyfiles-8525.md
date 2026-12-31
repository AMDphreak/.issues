---
title: Let Settings choose which Chrome and Edge profiles search bookmarks
repository: gelenmedya/rustyfiles
pull_number: 8525
url: https://github.com/gelenmedya/rustyfiles/pull/8525
submitted: 2026-12-31
status: submitted
media: raw_github
---

## Summary
Start menu search and HyperSearch read bookmarks from every Chrome and Edge profile folder on disk, so bookmarks from inactive secondary profiles show up unexpectedly in search results. Following your note on #7633 (and keeping `e1da9702e`'s rule against opening `Local State`), this PR lets users pick which browser profiles are searched in **Settings › Search › HyperSearch**, and searches only each browser's `Default` profile until other profiles are turned on.

- Adds `quick_search_bookmark_profiles: Option<Vec<String>>` (default `None`) using `"Browser/Folder"` keys such as `"Edge/Default"` and `"Chrome/Profile 1"`.
- Discovers profiles purely from subdirectories under `User Data` that contain a `Bookmarks` file (never opens `Local State` or `Preferences`).
- Turns **Search Chrome and Edge bookmarks too** into an expandable row with one switch per discovered profile; turning a switch freezes the chosen list into `Some(...)` so turning off every profile stays empty instead of falling back to `Default`.
- Updates `PRIVACY.md` to note the per-profile control and `Default` default.

If you'd prefer a different default (for example searching all profiles until one is turned off, or none until one is turned on), `bookmark_profile_selected` in `crates/rf-app/src/quick_search.rs` is a one-line change. Happy to adjust anything that doesn't fit the project's taste.

## What was wrong and why

`bookmark_files_in()` in `crates/rf-app/src/quick_search.rs` returned every subdirectory under Chrome's and Edge's `User Data` containing a `Bookmarks` file, with no way to exclude secondary profiles. Both HyperSearch and the Dock's Start menu search passed only `quick_search_bookmarks: bool`.

## What changed

- `crates/rf-settings/src/lib.rs`: added `quick_search_bookmark_profiles: Option<Vec<String>>` (default `None`).
- `crates/rf-app/src/quick_search.rs`: added `BookmarkProfile`, `bookmark_profiles_in`, `find_bookmark_profiles`, `bookmark_profile_selected`, natural sorting (`Default` first, then `Profile 1`, `Profile 2`, `Profile 10`), and threaded `Option<&[String]>` through `search`, `search_local`, `search_start`, `search_local_with`, and `QuickSearch::run_search`. Never touches `Local State`. Added unit test `bookmark_profiles_sort_default_first_and_default_to_only_default`.
- `crates/rf-app/src/dock/start.rs`: passed `s.quick_search_bookmark_profiles.as_deref()` into `quick_search::search_start`.
- `crates/rf-app/src/dock/search.rs`: updated two test calls to `search_local`.
- `crates/rf-app/src/settings_spec.rs`: registered `quick_search_bookmark_profiles` under `HyperSearch` (`Child`) and added its label.
- `crates/rf-app/src/settings_view.rs`: added background-cached `bookmark_profiles_pick` and `bookmark_profile_rows`, replacing the plain bookmark card with `toggle_expander("qs-bookmarks", ...)`.
- `crates/rf-app/src/i18n_en.rs`: added English pairs for the 3 new Turkish strings (please review the Turkish wording — I don't speak Turkish).
- `PRIVACY.md`: updated the browser bookmark note to mention `Default` and per-profile selection.

## Screenshot

![Bookmark profile switches in Settings -> HyperSearch](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-bookmark-search-all-profiles/settings-bookmark-profiles.png)

## How I tested it

On Windows 11 Pro 26H2 (Build 26300.10253):

- `scripts\cargo-guard.cmd test -p rf-settings` — 57 passed, 0 failed.
- `scripts\cargo-guard.cmd test -p rf-app --lib` — 3,315 passed, 0 failed, 20 ignored (including `bookmark_profiles_sort_default_first_and_default_to_only_default`, `bookmarks_are_found_by_the_profile_folders`, `every_struct_field_is_placed_once`, `every_label_is_drawn_with_its_field`, and `every_settings_text_has_a_turkish_source_and_its_english`).
- `scripts\cargo-guard.cmd check --workspace` — passed with no new warnings in the touched lines.
- `scripts\cargo-guard.cmd build -p rf-app --bin rustyfiles` — succeeded.
- Ran `target\debug\rustyfiles.exe --settings=search/hypersearch` in an isolated config dir (`RUSTYFILES_CONFIG_DIR=...`, `RUSTYFILES_MULTI_INSTANCE=1`): expanded **Search Chrome and Edge bookmarks too**, confirmed `Chrome · Default` and `Edge · Default` start **On** while secondary profiles (`Profile 1`, `Profile 2`) start **Off**, toggled `Edge · Profile 2`, and verified `settings.toml` persisted `quick_search_bookmark_profiles = ["Chrome/Default", "Edge/Default", "Edge/Profile 2"]`.

### Not tested

- Release build and `aarch64-pc-windows-msvc` cross-compile.
- Linux and macOS builds/tests.
- End-to-end Start menu / HyperSearch query against two live browser profiles in the same window (filtering logic is covered by unit tests).

Fixes #7537

Update note: Start and HyperSearch search only each browser's Default profile for bookmarks unless you turn on other profiles in Settings.
