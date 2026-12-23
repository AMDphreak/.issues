---
title: Scrolling inside Recycle Bin settings also scrolls the Recycle Bin list behind it
repository: gelenmedya/rustyfiles
issue_number: 5157
url: https://github.com/gelenmedya/rustyfiles/issues/5157
submitted: 2026-12-22
status: submitted
media: none
---

Scrolling inside the Recycle Bin settings dialog also scrolls the Recycle Bin list behind it. The modal backdrop catches clicks, so it looks like it blocks the list behind it, but mouse wheel events pass straight through to the list.

## Steps to reproduce

1. Open the Recycle Bin in RustyFiles with enough items for the list to scroll.
2. Open **Recycle Bin settings**.
3. Place the cursor inside the settings dialog (or over its dimmed backdrop) and scroll with the mouse wheel.

## Expected behavior

Scrolling inside the Recycle Bin settings dialog should only scroll the dialog itself (when its content overflows) and never scroll the Recycle Bin list behind it.

## Actual behavior

Scroll events reach both the settings dialog and the Recycle Bin list underneath.

## Cause

In `crates/rf-app/src/recycle_settings_view.rs` (`bin-settings-layer`), the fullscreen overlay `div` sets `.on_mouse_down(MouseButton::Left, |_, _, cx| cx.stop_propagation())` but is missing `.occlude()`. Other modal overlays in RustyFiles (for example `prompt.rs` and `prop_chooser.rs`) call `.occlude()` to stop hover and scroll hit-testing from reaching elements behind the overlay.

## Environment

- RustyFiles: 1.3.3 (confirmed on `main` commit `ff1ba072`)
- OS: Windows 11 Build 26300
