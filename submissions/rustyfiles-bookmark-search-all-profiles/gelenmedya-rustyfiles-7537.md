---
title: Start/HyperSearch indexes bookmarks from all Chrome/Edge profiles by default (including inactive profiles)
repository: gelenmedya/rustyfiles
issue_number: 7537
url: https://github.com/gelenmedya/rustyfiles/issues/7537
submitted: 2026-12-28
status: submitted
media: none
---

RustyFiles' Start menu search and HyperSearch currently read and index bookmarks from every Chrome and Microsoft Edge profile on disk by default, including inactive secondary profiles. That causes bookmarks from separate profiles to show up unexpectedly in Start search results without the user opting in to indexing those profiles.

## What happened

With default settings (`quick_search_bookmarks = true`), typing in either the RustyFiles Start menu or HyperSearch returns bookmark matches from all profiles listed in Chrome's and Edge's `Local State` file (`profile.info_cache`), not just the active profile or profiles the user explicitly enabled.

Users commonly keep separate browser profiles for work, testing, or private browsing, and do not expect bookmarks from an inactive secondary profile to surface in Start search results.

## Steps to reproduce

1. Have Microsoft Edge (or Google Chrome) configured with a default profile and at least one additional secondary profile containing bookmarks.
2. Run RustyFiles with its default settings (`dock_own_start = true`, `quick_search_bookmarks = true`).
3. Open the RustyFiles Start menu (or HyperSearch) and type a query matching a bookmark saved only in the inactive secondary profile.
4. That bookmark appears under **Bookmarks** in the search results.

## Expected behavior / Suggestion

Instead of unconditionally indexing every browser profile by default:

- **Make bookmark indexing opt-in on a per-profile basis** (list discovered Chrome/Edge profiles under **Settings → HyperSearch** so the user can choose which profiles are searched), **and/or**
- **Only index currently active profiles** (rather than every entry in `profile.info_cache`), so inactive/separate profiles never leak into Start or HyperSearch results.
- Consider defaulting `quick_search_bookmarks` to `false` (or requiring explicit profile selection) given the privacy surprise when multiple browser profiles exist.

## Cause

- `crates/rf-settings/src/lib.rs` (line 3273): `quick_search_bookmarks` defaults to `true`.
- `crates/rf-app/src/quick_search.rs` (`find_bookmark_files`, lines 429–448): reads `Local State` → `/profile/info_cache` for both `Google\Chrome\User Data` and `Microsoft\Edge\User Data` and adds `<profile>/Bookmarks` for every profile key with no active-profile check or per-profile filter.
- `crates/rf-app/src/dock/start.rs` (lines 882–883) and `crates/rf-app/src/quick_search.rs` (line 1684): both pass `s.quick_search_bookmarks` into `quick_search::search_local` / `search`.

Verified the same code and default are still present on `main` (`50ce8611d3c341ee99feefaf63ef2a2896604e29`).

## Workaround

Turn off **Settings → HyperSearch → Search Chrome and Edge bookmarks too** (`quick_search_bookmarks = false` in `%APPDATA%\rustyfiles\settings.toml`), though this disables bookmark search for all profiles including the primary one.

## Environment

- **rustyfiles version:** 1.3.5 (also verified on `main` at `50ce8611d3`)
- **Windows version:** Windows 11 Pro 26H2 (Build 26300.10253)
