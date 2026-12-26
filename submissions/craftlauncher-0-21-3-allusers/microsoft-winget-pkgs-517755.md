---
title: "[Package Issue]: ArtCraft.CraftLauncher 0.21.3 machine installer passes ALLUSERS=1 and fails 1925"
repository: microsoft/winget-pkgs
issue_number: 517755
url: https://github.com/microsoft/winget-pkgs/issues/517755
submitted: 2026-12-25
status: submitted
media: none
---

ArtCraft Launcher 0.21.3 still offers a machine installer that passes `ALLUSERS=1`. On this PC the update ran unelevated, Windows Installer returned 1925, and the launcher stayed on 0.19.2. The CraftLauncher WinGet spec says the launcher MSI is per-user only.

Local log backup: `images/craftlauncher-0-21-3-allusers/`. GitHub `--attach` does not take `.log` files, so the issue body quotes the WinGet and MSI lines instead.
