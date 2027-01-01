Follow-up on how Cursor got into `games.json`.

Echo's unknown-app rule is: if the foreground window covers its whole monitor, treat it as a game and name it from the window title. Cursor's process is `Cursor.exe`, and this Grok Build window's title is `Grok Build 3.37.9`, which is short enough to keep. That title became the game name.

The primary monitor has a taskbar, so a maximised Cursor window there does not cover the monitor. The second monitor's work area is the whole monitor. A maximised window on that screen fills it, and Echo counted it as a game. VS Code and Visual Studio were already on the ignore list. Cursor was not, so the title-bar window was remembered.

The open pull request now also stops treating a maximised window, or a window with a title bar, as fullscreen. Adding Cursor to the ignore list alone would still leave the next unknown desktop app on that second screen.

Comment: https://github.com/Resister0/echoclip/issues/30#issuecomment-8275473083
