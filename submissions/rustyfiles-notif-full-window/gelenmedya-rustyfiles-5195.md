---
title: Add a full multi-column Notifications window
repository: gelenmedya/rustyfiles
pull_number: 5195
url: https://github.com/gelenmedya/rustyfiles/pull/5195
submitted: 2026-12-23
status: submitted
media: raw_github
---

**What was wrong** (Related to discussion #5109)

Users who receive lots of notifications had to keep reopening the narrow dock flyout to review them, and clicking any notification dismissed the flyout. There was no way to view notifications in a persistent, resizable, multi-column window.

**What this changes**

- `crates/rf-app/src/dock/notif_window.rs` (new):
  - Adds a standalone, single-instance, resizable Notifications window (`--notifications`, matching the `--downloads` / `DownloadsWindow` pattern).
  - Packs whole app groups into responsive (`Otomatik`: 1–5 columns based on window width) or fixed (`1`–`4`) columns using shortest-column masonry packing (`pack_columns`), inside a scrollable viewport so a tall app group can exceed the window height while remaining groups roll into adjacent columns.
  - Keeps group order steady on removals (`keep_group_order`) so columns do not reshuffle while clearing.
  - Adds a toolbar with total count badge, column mode selector (`Otomatik` / `1`–`4`), Refresh, Do Not Disturb toggle, and Clear all.
  - Each app group card supports collapse/expand (chevron + count badge) and a hover-revealed group clear button (`Watch::remove_many`); each item supports hover-revealed `x` dismiss (stopping left mouse-down and click propagation). Clicking a notification activates/launches its app **without closing the Notifications window**.
  - Keeps the existing privacy contract: `listener::watch` runs only while the window is open and is dropped with the `Snapshot` on close; no notification text is logged or written to disk.
  - Adds unit tests for `auto_columns`, `effective_columns`, `pack_columns`, and `keep_group_order`.
- `crates/rf-app/src/dock/notif_view.rs`:
  - Adds an **Open in a window** button (`notif-open-window`, tooltip `t!("Ayrı pencerede aç")`) next to mute in the flyout header. Clicking it closes the flyout and launches `actions::open_notifications_window()`.
  - Makes `window_of` `pub(super)` for reuse by `notif_window`.
- `crates/rf-app/src/dock/actions.rs`:
  - Adds `notifications_window_args()` and `open_notifications_window()` plus unit test coverage.
- `crates/rf-app/src/lib.rs`, `crates/rf-app/src/workspace.rs`, `crates/rf-app/src/last_window.rs`:
  - Wires `--notifications` launch arg, single-instance IPC forwarding, and `last_window::settle` (so an open Notifications window keeps the process alive when no file manager window is open, and closing it settles cleanly).
- `crates/rf-win/src/toasts/mod.rs` & `crates/rf-win/src/toasts/listener.rs`:
  - Makes `group_key` `pub` and adds `Msg::RemoveMany(Vec<u32>)` / `Watch::remove_many` (note: this shared listener helper overlaps lightly with open PR #5165; easy to drop/rebase whichever merges second).
- `crates/rf-app/src/i18n_en.rs`:
  - Adds English pairs for `"Bu uygulamanın bildirimlerini temizle"` and `"Sütun sayısı"` (maintainers are welcome to refine the Turkish wording).

**Screenshot** (`RUSTYFILES_TOASTS_FAKE=many` — synthetic fixture data, no personal notifications):

![Multi-column Notifications window with three synthetic app groups](https://raw.githubusercontent.com/AMDphreak/.issues/main/images/rustyfiles-notif-full-window/notif-window-fake.png)

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- `cargo test -p rf-win --lib toasts`: `30 passed; 0 failed; 2 ignored`.
- `cargo test -p rf-app --lib notif`: `13 passed; 0 failed` (including `column_count_adapts_and_clamps_to_groups`, `pack_columns_keeps_tall_group_whole_and_rolls_others_over`, and `groups_keep_order_on_removal_and_move_up_on_arrival`).
- `cargo test -p rf-app --lib actions`: `21 passed; 0 failed`.
- `cargo test -p rf-app --lib last_window`: `3 passed; 0 failed`.
- `cargo check -p rf-app`: succeeded (removed unused `HashMap` import in `notif_window.rs` right before committing and re-checked).
- Live GUI verification on a combined local test build (`RUSTYFILES_CONFIG_DIR` isolated, `RUSTYFILES_MULTI_INSTANCE=1`, `RUSTYFILES_NO_DOCK=1`):
  - `rustyfiles.exe --notifications` with `RUSTYFILES_TOASTS_FAKE=many`: opened cleanly (`1134×747`, title `Notifications`, screenshot above), zero panics/errors in `rustyfiles.log`.
  - `rustyfiles.exe --notifications` with live Windows toast notifications (not screenshotted): opened cleanly and stayed alive past `last_window::settle` with zero panics/errors in `rustyfiles.log`.

**What I did not try**

- Did not interactively click through launching/dismissing every live Windows notification inside the open window yet.
