---
title: Read notifications in parallel and show loading state while opening
repository: gelenmedya/rustyfiles
pull_number: 5192
url: https://github.com/gelenmedya/rustyfiles/pull/5192
submitted: 2026-12-23
status: submitted
media: none
---

**What was wrong** (Fixes #5190)

With ~100 active Windows toast notifications, opening the notification panel took ~2.5 s before showing anything, and displayed an empty area in the meantime:

- `toasts_probe` measured `first callback after 2487 ms` for 103 toasts across 10 apps.
- Sequential `item.AppInfo` calls accounted for ~1,566 ms of that (while `GetNotificationsAsync(Toast)` took ~500 ms and `Visual`/`Text` took ~336 ms).
- `listener::watch()` ran `watch_dir()` synchronously on the UI thread during `NotifView::on_open()`.
- `NotifView::render()` rendered an empty `div().flex_1()` while `snapshot` was `None`.

**What this changes**

- `crates/rf-win/src/toasts/mod.rs`:
  - Adds `READ_PARALLEL_MIN` (16), `READ_MAX_WORKERS` (8), and pure `read_worker_count(items)`.
  - Adds unit test `read_worker_count_scales_and_caps`.
- `crates/rf-win/src/toasts/listener.rs`:
  - Moves `watch_dir()` setup into the `rf-toasts` worker thread right after `init_mta()`, so `on_open()` never blocks the UI thread.
  - Fans out per-item `read_toast` calls across bounded MTA threads using `std::thread::scope` when `items.len() >= READ_PARALLEL_MIN` (flattening results in original chunk order, zero new dependencies).
- `crates/rf-app/src/dock/notif_view.rs`:
  - Renders a centered loading state (bell icon + existing `t!("Yükleniyor…")` / `"Loading…"`) while `snapshot` is `None`.

**How I tried it**

- Windows 11 Build 26300 (`rustc 1.100.1`).
- `cargo test -p rf-win --lib toasts`: `31 passed; 0 failed; 2 ignored` (including `read_worker_count_scales_and_caps`).
- `cargo test -p rf-app --lib notif`: `10 passed; 0 failed`.
- `cargo run -p rf-win --example toasts_probe --offline`:
  - Before (103 toasts): `first callback after 2487 ms`.
  - After (104 toasts): `first callback after 797 ms` (~3.1x faster end-to-end; `draw order has 104 ids, all different: true`).
- 0 new warnings in touched files.

**What I did not try**

- Did not interactively click the bell icon in a running GUI build after this change.
