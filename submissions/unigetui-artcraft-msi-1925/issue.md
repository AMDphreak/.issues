UniGetUI started an ArtCraft Launcher WinGet update without elevation. The MSI is an all-users package (`ALLUSERS = 1`) and failed with Windows Installer 1925, then 1603. The operation history records `RanElevated: false`.

LibreOffice and HandBrake updates started in the same second and both failed with `0x80070020` (file in use). UniGetUI already runs up to 10 operations in parallel (`ParallelOperationCount` is 10). Parallel updates that share installer files or dependency installers can lock each other.

Grok Bot failed with installer exit 2 while `Grok Bot.exe` was running, which is the package refusing a live replace, not a hash failure. A later manual WinGet update succeeded.

Please elevate machine-scope MSI updates, and serialize updates that share files or that the running app must close first.
