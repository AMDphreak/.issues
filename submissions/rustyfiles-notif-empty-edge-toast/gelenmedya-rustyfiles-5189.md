---
title: Notification panel shows empty cards for whitespace-only / zero-content notifications (e.g. Microsoft Edge)
repository: gelenmedya/rustyfiles
issue_number: 5189
url: https://github.com/gelenmedya/rustyfiles/issues/5189
submitted: 2026-12-23
status: submitted
media: none
---

The notification panel can render an empty card with only a timestamp when an app posts a whitespace-only or zero-content toast notification (for example, Microsoft Edge). Neither the listener nor the panel skips blank text elements or notifications with no readable text left.

## Evidence (metadata only — no notification text read)

Checking active Windows toast notifications on Windows 11 Build 26300:

- Microsoft Edge toast ID `251678` (`Microsoft.MicrosoftEdge.Stable_8wekyb3d8bbwe!App`, `Template: ToastGeneric`, `Hints: hint-originalTemplate=ToastGeneric`) contains only two whitespace `<text>` elements: `"\n\t\t\t"` (len 4) and `"\n\t\t"` (len 3).
- Running RustyFiles' own `toasts_probe` confirms:

```text
first callback after 2487 ms: access Granted, 103 notifications
groups: 10  with an app id: 103  with a title: 102  with a body: 103
```

## Cause

- In `crates/rf-win/src/toasts/listener.rs` (`read_toast`), `title` is trimmed (`""`), `body` is left untrimmed (`"\n\t\t"`), and blank text elements are neither filtered out nor used to drop zero-content toasts.
- `notif_view.rs` then clamps `body` via `body_lines("\n\t\t")` -> `""`, leaving an empty notification card.
- In `count_now`, `readable_count` checks only `item.Id().ok()`, so filtering out zero-content toasts in `read_toast` should also be matched in `count_now` to preserve badge/panel count parity (issue #4843).

## Expected behavior

- Whitespace-only text elements are skipped (and leading blank elements do not leave a blank title above real text).
- Notifications with no visible text left after trimming and `ms-resource:` resolution are omitted from both the panel list and the bell badge count.

## Environment

- RustyFiles: `upstream/main` commit `42d03281`
- OS: Windows 11 Build 26300
