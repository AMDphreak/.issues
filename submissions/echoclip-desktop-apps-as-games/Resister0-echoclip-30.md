---
title: Maximised Cursor and other desktop apps are treated as games
repository: Resister0/echoclip
issue_number: 30
url: https://github.com/Resister0/echoclip/issues/30
submitted: 2027-01-01
status: submitted
media: none
---

Echo treated maximised desktop apps as games and kept them in the remembered games list. On this PC, `games.json` listed Cursor as "Grok Build", Remote Desktop (`msrdc.exe`), and Screen Snap (`screen-snap-gui.exe`). VS Code and Visual Studio are already ignored when a window fills the monitor; Cursor was not.

The recognition rule is the bug. An unknown program counts as a game when its window covers a monitor, and the game name is taken from the window title. The second monitor here has no taskbar, so a maximised Cursor window fills that screen. Echo stored the title "Grok Build" with `Cursor.exe`.

The replay buffer default is still "Desktop + games", so Echo records the desktop unless Settings is set to games only. That default is separate. The bug is that a maximised editor or remote-desktop window counted as a game, which also matters if recording is limited to games.

### Environment

- Echo 2.0.71 on Windows 11
- Dual monitors. The second monitor has no taskbar, so a maximised window covers it
- Cursor maximised; window title "Grok Build 3.37.9"; process `Cursor.exe`
- Settings: `only_while_game` false, `fullscreen_games` true, empty `my_games`

### Steps

1. Maximise Cursor (or Remote Desktop, or Screen Snap) on a monitor with no taskbar, so the window covers that monitor.
2. Leave Echo running with the default recorder settings.
3. Open `%APPDATA%\EchoClip\games.json`.

### Expected

Cursor, Remote Desktop, and Screen Snap stay desktop apps. A maximised window is not a fullscreen game. They do not appear in the games list, and they do not count as a game for "only while a game is open".

### Actual

Echo wrote those apps into `games.json` as games. The name came from the window title. The ignore list already covers `code` and `devenv`, but not `cursor`. Covering the monitor was enough.

Follow-up comment: https://github.com/Resister0/echoclip/issues/30#issuecomment-8275473083
