---
title: Skip zero-content notifications and blank leading text elements
repository: gelenmedya/rustyfiles
pull_number: 5191
url: https://github.com/gelenmedya/rustyfiles/pull/5191
submitted: 2026-12-23
status: submitted
media: none
---

**What was wrong** (Fixes #5189)

Whitespace-only / zero-content toast notifications (for example, Microsoft Edge toast ID `251678`, whose `ToastGeneric` `<text>` elements are only `"\n\t\t\t"` and `"\n\t\t"`) were still kept by `read_toast` and `count_now`. `read_toast` trimmed `title` to `""`, left `body` untrimmed as `"\n\t\t"`, and rendered an empty notification card in the panel with only a timestamp.

**What this changes**

- `crates/rf-win/src/toasts/mod.rs`:
  - Adds pure `toast_texts(elements) -> Option<(String, String)>`: trims every text element, filters out blank ones, clamps the first non-empty element to `MAX_TITLE` chars and the rest (joined with `"\n"`) to `MAX_BODY` chars, and returns `None` when nothing readable remains.
  - Adds unit test `zero_content_toasts_and_blank_leading_elements_are_skipped`.
- `crates/rf-win/src/toasts/listener.rs`:
  - Uses `toast_texts` in `read_toast` (removing the now-unused private `cut` helper).
  - Adds `has_visible_text` in `count_now` (resolving `ms-resource:` references lazily via `AppInfo::Package` only when an element is actually a resource reference) so the bell badge count stays in sync with the panel list (preserving #4843).

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- `cargo test -p rf-win --lib toasts`: `31 passed; 0 failed; 2 ignored` (including `zero_content_toasts_and_blank_leading_elements_are_skipped`).
- `cargo run -p rf-win --example toasts_probe --offline`:
  - Before (103 toasts): `groups: 10`, `with a title: 102`, `with a body: 103`, `first count: 103`.
  - After (103 readable toasts, 1 new real toast had arrived between runs): `groups: 9` (the empty Microsoft Edge group is gone), `with a title: 103`, `with a body: 103`, `first count: 103` (panel and badge match).
- 0 new warnings in touched files.

**What I did not try**

- Did not interactively open the notification panel in a running GUI build after this change.
