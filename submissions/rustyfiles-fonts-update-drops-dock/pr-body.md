## Summary

Hi! Opening Fonts while an update was waiting applied that update, then started rustyfiles again with the Fonts argument. That process handed Fonts to Explorer and exited, so the Dock did not come back.

This PR tries to leave a waiting update alone when the start is a shell place:

- `applies_update_at_start` returns false for `::{CLSID}` and `shell:` arguments
- the next start the user means as "open rustyfiles" still applies the update
- tests cover Fonts, a bare CLSID, `shell:Fonts`, and `Shell:ControlPanelFolder`

Issue 4907 was a `--settings=dock` start in shell mode. This one is a Fonts / Control Panel start beside Explorer.

Happy to adjust anything that doesn't fit the project's taste.

Fixes #6154

## How to try it

1. `cargo test -p rf-app -p rf-win -p rf-core`
2. The live 1.3.4 install on this PC was not used for a real update cycle. I did not reproduce the Fonts update on a window after the change.

## What I did not try

The change was not run on a real rustyfiles window. Windows 10 was not tried.
