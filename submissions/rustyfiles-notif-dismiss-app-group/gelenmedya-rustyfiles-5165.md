---
title: Allow clearing one app's notifications from its group heading
repository: gelenmedya/rustyfiles
pull_number: 5165
url: https://github.com/gelenmedya/rustyfiles/pull/5165
submitted: 2026-12-22
status: submitted
media: none
---

**What was wrong** (Fixes #5159)

The notification panel only offered dismissing one notification at a time or clearing every notification across all apps. When one app built up 20+ notifications alongside other apps you want to keep, there was no way to clear just that app's group.

**What this changes**

- `crates/rf-win/src/toasts/listener.rs`:
  - Adds `Msg::RemoveMany(Vec<u32>)` and `Watch::remove_many(&self, ids: Vec<u32>)`.
  - Handles `Msg::RemoveMany` by deduplicating IDs, updating `RemoveWatch`, retaining on the fake list, or iterating `RemoveNotification(id)` on the real listener (matching `Msg::Clear`, since `ClearNotifications()` fails for unpackaged apps). Logs counts and the first error code only, never notification text. Sets `refused` only when all items in the batch fail.
- `crates/rf-app/src/dock/notif_view.rs`:
  - Extends `Gone` with `Group(Vec<u32>)` and wires `remove_group`.
  - Adds a hover-revealed right-edge `x` button (`notif-group-x`) to each app group heading (`notif-group-head`) when removal is offered, stopping left mouse-down and click propagation.
- `crates/rf-app/src/i18n_en.rs`:
  - Adds `("Bu uygulamanın bildirimlerini temizle", "Clear notifications from this app")` (maintainers are welcome to refine the Turkish wording).
- `crates/rf-app/src/dock/notif_model.rs`:
  - Adds `"Bu uygulamanın bildirimlerini temizle"` to the i18n pair test.

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- `cargo test -p rf-win --lib toasts`: `30 passed; 0 failed; 2 ignored`.
- `cargo test -p rf-app --lib notif`: `10 passed; 0 failed` (including `the_missing_access_is_one_line_in_both_languages`, covering the new key).
- 0 new warnings in touched files.

**What I did not try**

- Did not interactively test hovering/clicking the group heading button in a running build yet.
