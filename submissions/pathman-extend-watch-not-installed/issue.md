The Pathman installers put the shim folders at the front of User PATH once, then never keep them there. Later installers prepend their own folders, and nothing is running to put the shims back.

`pathman extend watch` already listens for Registry PATH writes with `RegNotifyChangeKeyValue` and re-runs `extend sync`, which calls `ensureShimDirsAtTop`. The Pathman and Pathman GUI installers only run `extend sync` in post-install. They do not register a logon task or start the watcher. On this PC the shims sat at User PATH indices 1 and 2 behind Python Launcher, with no `extend watch` process.

The watcher does not poll PATH in a loop for the common case: Windows signals the event when a value under the Environment key is written. A 30-second directory mtime poll covers new binaries in overflow folders.

Please register `extend watch` at logon the same way Explorer PATH Fix already registers `watch --shells`, and start it after install.
