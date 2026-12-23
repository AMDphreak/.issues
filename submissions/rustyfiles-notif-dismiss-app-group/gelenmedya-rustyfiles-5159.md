---
title: Notification panel: allow dismissing all notifications from a single app group
  repository: gelenmedya/rustyfiles
  issue_number: 5159
  url: https://github.com/gelenmedya/rustyfiles/issues/5159
  submitted: 2026-12-22
  status: submitted
  media: none
---

The notification panel only lets you dismiss one notification at a time or clear every notification from every app. There is no way to dismiss all notifications belonging to a single app group.

## Problem

When one chat or mail app builds up 20+ notifications alongside other apps you still want to keep, the only options today are clicking `x` on each notification individually or pressing **Clear all** and losing every other app's notifications too.

## Suggested behavior

- Show a per-app dismiss button on each app group heading (matching the existing hover/row pattern) when removal is offered.
- Clicking it animates out and removes only that group's listed notification IDs via a batched `Msg::RemoveMany(Vec<u32>)` on the listener thread (iterating `RemoveNotification(id)` the same way `Msg::Clear` does, since `ClearNotifications()` fails for unpackaged apps).
- Keep the existing `refused` and logging conventions (counts and first error code only, never notification text).

## Environment

- RustyFiles: 1.3.3 (confirmed on `main` commit `ff1ba072`)
- OS: Windows 11 Build 26300
