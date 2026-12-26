---
title: Unity.UnityHub listed as upgradable, then upgrade returns 0x8A15002B
repository: microsoft/winget-cli
issue_number: 6789
url: https://github.com/microsoft/winget-cli/issues/6789
submitted: 2026-12-25
status: submitted
media: none
---

WinGet lists Unity Hub as upgradable to 4.0.4, then `winget upgrade --id Unity.UnityHub --exact` says no available upgrade and returns `0x8A15002B`. The MSIX Hub on this PC is 4.0.2. A leftover `Unity Hub 3.22.6` uninstall entry and the Unity editor are also correlated to `Unity.UnityHub`.

Local log backup: `images/unityhub-no-applicable-upgrade/`. GitHub `--attach` does not take `.log` files, so the issue body describes the list/upgrade mismatch instead.
