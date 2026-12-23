---
title: Notification panel: dismissing notifications one by one is slow, dismissed items reappear, and groups jump
  repository: gelenmedya/rustyfiles
  issue_number: 5158
  url: https://github.com/gelenmedya/rustyfiles/issues/5158
  submitted: 2026-12-22
  status: submitted
  media: none
---

Dismissing notifications one by one in the notification panel feels sluggish, dismissed items often pop back into the list (sometimes looking like they moved to the end), and groups jump around while clearing. Rapidly clicking dismiss can also appear to wipe out an entire app's notifications or shift another row under the pointer.

## Steps to reproduce

1. Have ~100 active Windows toast notifications across several apps (in our test: 101 toasts across 10 apps, with timestamps interleaved between apps).
2. Open RustyFiles' notification panel.
3. Click the `x` button on several notifications from the same app in quick succession.

## Expected behavior

- Dismissing a notification should start telling Windows promptly while the slide-out finishes.
- Multiple rapid dismissals should batch their follow-up refresh instead of running a full `GetNotificationsAsync(Toast)` read after every single click.
- Dismissed notifications should stay hidden while Windows confirms removal (and collapse out of the layout once their slide-out completes instead of leaving 92 px blank gaps).
- App groups should not jump to a different position while you are only removing notifications from a group.
- Clicking a notification's `x` button should never let the left mouse-down leak to the row behind it.

## Actual behavior

Measured on Windows 11 Build 26300 with 101 active toasts:

- A single `GetNotificationsAsync(Toast)` call takes about **484 ms** on this machine.
- `NotifView::leave()` (`crates/rf-app/src/dock/notif_view.rs`) waits `LEAVE_MS` (220 ms) _before_ sending `Msg::Remove(id)` to the listener thread.
- `crates/rf-win/src/toasts/listener.rs` immediately runs a full blocking `read(listener)` after every single `Msg::Remove(id)` without draining queued removals.
- `LEAVE_HOLD_MS` (`crates/rf-app/src/dock/notif_model.rs`) is `1500 ms`, which is shorter than `POLL_EVERY` (`2 s`) and shorter than a 3+ click removal backlog. When the confirmation read has not landed within 1500 ms, `me.leaving.retain(...)` drops the ID and snaps the notification back into view.
- Dismissed rows stay in `render_list` at `opacity(0.0)`, leaving blank 92 px holes until Windows removes them.
- `NotifView::apply()` re-sorts all groups newest-first on every snapshot via `toasts::group`. Dismissing the newest toast in an interleaved group drops that group behind other apps, which can look like the whole group vanished; rapid clicks as rows shift can also land on a row body and activate the app (many apps clear their own toast group when focused).
- In `render_item`, the `x` button stops `on_click` propagation, but does not stop `MouseButton::Left` `on_mouse_down` propagation.
- On the listener side, a single `RemoveNotification` error (for example an already-gone toast) sets `refused = true` globally and hides every `x` button.

## Notes

- No notification text was read or logged while measuring this.
- Log also shows the existing issue #824 circuit breaker firing on this machine (`notifications (dot): the folder keeps changing after self-writing reads; stopping hint reads until the panel opens`).

## Environment

- RustyFiles: 1.3.3 (confirmed on `main` commit `ff1ba072`)
- OS: Windows 11 Build 26300
