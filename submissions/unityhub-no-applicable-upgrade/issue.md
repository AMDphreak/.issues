WinGet lists Unity Hub as upgradable to 4.0.4, then `winget upgrade --id Unity.UnityHub --exact` says no available upgrade and returns `0x8A15002B`. The MSIX Hub on this PC is 4.0.2. A leftover `Unity Hub 3.22.6` uninstall entry and the Unity editor are also correlated to `Unity.UnityHub`.

UniGetUI offered `< 4.0.3.65535 -> 4.0.4.65535` and the same winget update failed. The same `0x8A15002B` already happened on 2026-12-09 for 4.0.3.

### Relevant area(s)

WinGet CLI

### Relevant command(s)

- winget list
- winget upgrade

### Brief description of your issue

`winget list --id Unity.UnityHub` currently prints three rows:

```
Unity 6000.6.12f1 Unity.UnityHub > 4.0.4.65535 winget
Unity Hub         Unity.UnityHub < 4.0.3.65535 winget
Unity Hub 3.22.6  Unity.UnityHub 3.22.6.65535  winget
```

`Get-AppxPackage *UnityHub*` is `UnityTechnologies.UnityHub` 4.0.2.65535. HKLM uninstall still has `Unity Hub 3.22.6`. `winget show --id Unity.UnityHub --exact` offers MSIX 4.0.4.65535.

`winget upgrade --id Unity.UnityHub --exact` then prints "No available upgrade found" / "No newer package versions are available from the configured sources" and exits `0x8A15002B`. The log finds one app, then terminates at `UpdateFlow.cpp` without downloading.

### Steps to reproduce

1. Have Unity Hub MSIX 4.0.2 installed, leftover ARP `Unity Hub 3.22.6`, and Unity editor 6000.6.12f1.
2. Run `winget list --id Unity.UnityHub`.
3. Run `winget upgrade --id Unity.UnityHub --exact`.

### Expected behavior

WinGet upgrades the installed Unity Hub MSIX from 4.0.2 to 4.0.4, or it does not list an upgrade it cannot apply. The Unity editor and the leftover 3.22.6 uninstall entry should not block or confuse the Hub upgrade.

### Actual behavior

List/UniGetUI show an available Hub upgrade. Upgrade then reports no applicable update (`0x8A15002B`). Hub stays on 4.0.2.

### Environment

```
Windows Package Manager v1.30.320
Windows: Windows.Desktop v10.0.26300.10253
Package: Microsoft.DesktopAppInstaller v1.30.320.0
```

UniGetUI 2027.1.0 called `winget update --id "Unity.UnityHub" --exact --source winget --silent --include-unknown --force` and got the same `0x8A15002B`.

WinGet list and update logs from this PC are attached.
