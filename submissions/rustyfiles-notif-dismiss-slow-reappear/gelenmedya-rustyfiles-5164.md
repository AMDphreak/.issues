---
title: Batch notification dismissals and keep groups steady while clearing
repository: gelenmedya/rustyfiles
pull_number: 5164
url: https://github.com/gelenmedya/rustyfiles/pull/5164
submitted: 2026-12-22
status: submitted
media: none
---

**What was wrong** (Fixes #5158)

Dismissing notifications one by one in the notification panel felt sluggish, dismissed items snapped back into the list while Windows was still catching up, and app groups jumped around when clearing items. On Windows 11 Build 26300 with 101 active toasts:

- A single `GetNotificationsAsync(Toast)` read takes ~484 ms.
- `NotifView::leave()` waited `LEAVE_MS` (220 ms) before sending `Msg::Remove(id)` to the listener thread.
- `listener.rs` ran a full blocking `read(listener)` after every single `Msg::Remove(id)` without draining queued removals.
- `LEAVE_HOLD_MS` (1500 ms) was shorter than `POLL_EVERY` (2 s) and a 3+ click backlog, so dismissed items popped back into view.
- Dismissed rows stayed in `render_list` at `opacity(0.0)`, occupying blank 92 px holes until Windows confirmed removal.
- `NotifView::apply()` re-sorted every group newest-first on every snapshot, so removing the newest toast from an interleaved group dropped that group below other apps.
- The `x` button stopped `on_click` propagation, but not `MouseButton::Left` `on_mouse_down`.
- A single `RemoveNotification` error (including `ERROR_NOT_FOUND` / `0x80070490` for an already-gone toast) set `refused = true` globally and hid all `x` buttons.

**What this changes**

- `crates/rf-win/src/toasts/mod.rs`:
  - Adds `REMOVE_SETTLE` (250 ms), `REMOVE_MAX_WAIT` (750 ms), `HR_NOT_FOUND` (`0x80070490`), `batch_refused(total, succeeded, non_not_found_failed)`, and `remove_burst_due(burst)`.
  - Makes `group_key` `pub` so `notif_model` reuses the exact grouping rule without duplicating it.
  - Adds unit tests `already_gone_notifications_do_not_hide_remove_buttons` and `remove_burst_debounces_and_caps_at_max_wait`.
- `crates/rf-win/src/toasts/listener.rs`:
  - Drains queued `Msg::Remove` messages via `rx.try_recv()` (preserving `Quit`, `Clear`, `Hint`, and `Read` in a `VecDeque`) and deduplicates IDs before calling `RemoveNotification`.
  - Debounces the follow-up `read(listener)` call with `remove_burst_due` instead of using a potentially stale `last_read + poll` deadline or reading synchronously after every single click, and gates `Fake::Arriving` pushes on `remove_burst.is_none()`.
  - Uses `HR_NOT_FOUND` and `batch_refused` so an already-gone toast or partial batch does not hide every `x` button globally.
- `crates/rf-app/src/dock/notif_model.rs`:
  - Raises `LEAVE_HOLD_MS` from `1500` to `4000` (above `POLL_EVERY` + debounce + WinRT read).
  - Adds pure `is_hidden_leaving` and `keep_group_order` (groups with new arrivals move to the top; groups with only removals keep their previous order).
  - Adds unit test `groups_keep_order_on_removal_and_move_to_top_on_arrival`.
- `crates/rf-app/src/dock/notif_view.rs`:
  - Sends `ask(self)` immediately on dismissal (concurrent with the 220 ms slide-out animation).
  - Adds a generation token (`leave_gen`) so a stale fallback timer cannot clear a later re-dismissal of the same ID.
  - Uses `keep_group_order` in `apply()`.
  - Collapses items (and empty group headings) out of `render_list` once `is_hidden_leaving` is true.
  - Stops `MouseButton::Left` `on_mouse_down` propagation on each row's `x` button.

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- `cargo test -p rf-win --lib toasts`: `32 passed; 0 failed; 2 ignored` (including `already_gone_notifications_do_not_hide_remove_buttons` and `remove_burst_debounces_and_caps_at_max_wait`).
- `cargo test -p rf-app --lib notif`: `11 passed; 0 failed` (including `groups_keep_order_on_removal_and_move_to_top_on_arrival`).
- 0 new warnings in touched files.

**What I did not try**

- Did not interactively test against live Windows toast notifications or `RUSTYFILES_TOASTS_FAKE=many` / `arriving` in a running build.
