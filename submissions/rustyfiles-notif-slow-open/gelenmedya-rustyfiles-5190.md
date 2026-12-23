---
title: Notification panel takes ~2.5 s to show notifications after clicking the bell (sequential AppInfo calls + blank loading state)
repository: gelenmedya/rustyfiles
issue_number: 5190
url: https://github.com/gelenmedya/rustyfiles/issues/5190
submitted: 2026-12-23
status: submitted
media: none
---

Clicking the bell to open the notification panel can take ~2.5 seconds before any notifications appear when there are ~100 active toasts, showing a blank space in the meantime instead of a loading state.

## Measurements (Windows 11 Build 26300, 103 active toasts across 10 apps)

Running RustyFiles' own `toasts_probe`:

```text
first callback after 2487 ms: access Granted, 103 notifications
```

Breaking down each WinRT call across the 103 items (metadata only, no notification text printed):

- `GetNotificationsAsync(Toast)`: ~478–706 ms
- Sequential `item.AppInfo` × 103: ~1,566 ms (dominant cost)
- Sequential `Visual` + `GetBinding("ToastGeneric")` + `GetTextElements` + reading `.Text` × 103: ~336 ms

Testing parallel MTA reading across 8 threads on the same 103 items in a cold process reduced the per-item loop from **2,325 ms** (sequential) down to **101 ms** (parallel), bringing the cold total down to **~807 ms** (`GetAsync=706ms + Par8=101ms`).

## Additional causes on open

- `listener::watch()` runs `watch_dir()` synchronously on the UI thread during `NotifView::on_open()`.
- `NotifView::render()` renders an empty `div().flex_1()` while `snapshot` is `None`, rather than showing a loading indicator.

## Expected behavior

- Move `watch_dir()` setup into the `rf-toasts` worker thread so `on_open()` never blocks the UI thread.
- Read `UserNotification` properties in parallel across bounded MTA worker threads (preserving original order) when the list is large enough to benefit.
- Show a lightweight centered loading state (`"Yükleniyor…"` / `"Loading…"`) while waiting for the first snapshot.

## Environment

- RustyFiles: `upstream/main` commit `42d03281`
- OS: Windows 11 Build 26300
