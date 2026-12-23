---
title: Stop scrolling the Recycle Bin behind its settings dialog
repository: gelenmedya/rustyfiles
pull_number: 5161
url: https://github.com/gelenmedya/rustyfiles/pull/5161
submitted: 2026-12-22
status: submitted
media: none
---

**What was wrong** (Fixes #5157)

Opening **Recycle Bin settings** and scrolling inside the dialog (or over its dimmed backdrop) also scrolled the Recycle Bin list behind it. The modal layer stopped left mouse-down propagation, but did not occlude wheel/hover hit-testing.

**What this changes**

- `crates/rf-app/src/recycle_settings_view.rs`: adds `.occlude()` on `bin-settings-layer` after `.bg(hsla(0., 0., 0., 0.35))`, matching the other modal overlays in the app (such as `prompt.rs` and `prop_chooser.rs`).

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- Compiled `rf-app` lib test target cleanly (`cargo test -p rf-app --lib recycle_settings`, 0 warnings added; 0 tests matched the `recycle_settings` filter out of 2159).
- Verified the fix matches existing modal overlays in the codebase (`prompt.rs`, `prop_chooser.rs`).

**What I did not try**

- Did not interactively open Recycle Bin settings in a running build and scroll against the Recycle Bin list.
