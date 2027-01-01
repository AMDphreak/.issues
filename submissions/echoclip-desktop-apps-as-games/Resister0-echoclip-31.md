---
title: Don't treat maximised Cursor and other desktop apps as games
repository: Resister0/echoclip
pull_number: 31
url: https://github.com/Resister0/echoclip/pull/31
submitted: 2027-01-01
status: submitted
media: none
---

## Summary

Hi! Maximised desktop apps were landing in Echo's games list. On this PC the second monitor has no taskbar, so a maximised Cursor window filled that screen. Echo treats any unknown window that covers a monitor as a game, and it used the window title, so `games.json` got "Grok Build" pointing at `Cursor.exe`. Remote Desktop and Screen Snap were stored the same way.

This PR tries to keep those desktop windows out of game detection:

- A maximised window, or a window with a title bar, no longer counts as fullscreen just because it covers the monitor
- Cursor, Remote Desktop, and Screen Snap stay off the ignore-list path as well, and names already stored in `games.json` are dropped the next time Echo reads the list
- The same maximised-window check is on the Linux size fallback, so a maximised window is not treated as fullscreen there either

Known games and games added by hand still count in a window. Borderless and exclusive fullscreen windows with no title bar still count as games when Echo does not know the program.

Happy to adjust anything that doesn't fit the project's taste.

Fixes #30
