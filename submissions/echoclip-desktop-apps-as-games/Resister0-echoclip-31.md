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

Hi! Maximised desktop apps were landing in Echo's games list. On my PC that included Cursor, Remote Desktop, and Screen Snap. VS Code and Visual Studio already stay off that list when they fill the monitor.

This PR tries to keep those desktop apps out of game detection:

- Ignore Cursor, Grok Bot, Remote Desktop, and Screen Snap the same way as other maximised desktop programs
- Drop any of those names already stored in `games.json` the next time Echo reads the list
- Add a unit test for the maximised desktop-app case

The default recorder mode is still "Desktop + games". This change is about game detection, not that setting.

Happy to adjust anything that doesn't fit the project's taste.

Fixes #30
