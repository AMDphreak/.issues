A waiting update was applied when rustyfiles was started to open Fonts. The updater then started rustyfiles again with that same Fonts argument. The new process handed Fonts to Explorer and exited, and the Dock did not come back.

### What happened?

On 24 December 2026, rustyfiles 1.3.3 was running beside Explorer with the Dock on, and the default folder handler. An update to 1.3.4 was already downloaded. Opening Fonts started `rustyfiles.exe` with `::{26EE0668-A00A-44D7-9371-BEB064C98683}\1\Fonts`. That start applied the waiting update. Velopack ended the running rustyfiles processes and the shell guard, then started 1.3.4 with the Fonts argument. That process handed Fonts to Explorer and ended. The Dock was gone.

Issue 4907 was a different start (`--settings=dock`) in shell mode. This one is a shell-place start beside Explorer.

### Steps to reproduce

1. Install rustyfiles, turn the Dock on, and make rustyfiles the default folder handler. Leave Explorer as the shell.
2. Let an update download and wait.
3. Open Fonts (or another `::{CLSID}` / `shell:` place Windows sends to the default folder handler).

### What the updater log shows (local time)

| Time     |                                                                                                             |
| -------- | ----------------------------------------------------------------------------------------------------------- |
| 21:42:13 | `Command: Apply`, `Silent: false`, `Exe Args: Some(["::{26EE0668-A00A-44D7-9371-BEB064C98683}\\1\\Fonts"])` |
| 21:42:14 | Updater ends three `rustyfiles.exe` processes and `rustyfiles-shellguard.exe`                               |
| 21:42:18 | Starts `rustyfiles.exe ::{26EE0668-A00A-44D7-9371-BEB064C98683}\1\Fonts`                                    |

`applies_update_at_start` treats a first argument that does not start with `--` as a start the user meant, so a Fonts start applies the waiting update. Velopack then passes that start's arguments on. `lib.rs` hands a shell place to Explorer and returns before `activate_main_services`, so the Dock is not started again. Beside Explorer, `lost_guard` does nothing while Explorer is up.

### Expected

A Fonts start should open Fonts and leave the waiting update for the next start the user means as "open rustyfiles". The Dock should stay.

### rustyfiles version

1.3.3 updating to 1.3.4 (still the behaviour on current `main`)

### Windows version

Windows 11, build 26300

### Log or screenshot

Updater log lines above are from `%LOCALAPPDATA%\velopack\velopack_rustyfiles.log`.
