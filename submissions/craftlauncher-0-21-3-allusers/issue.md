ArtCraft Launcher 0.21.3 still offers a machine installer that passes `ALLUSERS=1`. On this PC the update ran unelevated, Windows Installer returned 1925, and the launcher stayed on 0.19.2. The CraftLauncher WinGet spec says the launcher MSI is per-user only.

The 0.21.3 manifest has both a user entry and a machine entry with `InstallerSwitches.Custom: ALLUSERS=1`. That machine entry came from the same fix as the other ArtCraft apps in #513535 / #517192. The launcher spec at https://github.com/storytold/craft-launcher/blob/main/docs/winget-spec.md says CraftLauncher should have the user entry only, `RequireExplicitUpgrade: true`, and a per-user MSI.

### Category of the issue

Installation issue.

### Brief description of your issue

`winget update --id ArtCraft.CraftLauncher` selected the machine installer and ran:

```
Installer args: /quiet /norestart /log "...\ArtCraft.CraftLauncher.0.21.3-26-12-25-21-25-35.log" ALLUSERS=1
```

The MSI log then shows:

```
Product: ArtCraft Launcher -- Error 1925. You do not have sufficient privileges to complete this installation for all users of the machine.
Property(S): ALLUSERS = 1
Property(S): INSTALLFOLDER = C:\Users\rjamd\AppData\Local\Programs\ArtCraft Launcher\
Installation success or error status: 1603
```

Installed copy: ArtCraft Launcher 0.19.2. Files are under `%LOCALAPPDATA%\Programs\ArtCraft Launcher`. Uninstall is registered in HKLM as `{FB9F21B4-8E3C-4926-8BB5-12E65E7BBE86}`. UniGetUI recorded `RanElevated: false`. The same 1925/1603 happened for 0.21.2 earlier the same evening.

### Steps to reproduce

1. Have ArtCraft Launcher 0.19.2 installed on Windows 11.
2. Run `winget update --id ArtCraft.CraftLauncher --exact --source winget` without elevation, or let UniGetUI start that update.
3. Watch winget pass `ALLUSERS=1` and the MSI fail with 1925 then 1603.

### Actual behavior

The upgrade fails. The installed version stays 0.19.2. winget reports installer exit 1603 / `0x8A150049`.

### Expected behavior

CraftLauncher upgrades in the per-user scope the launcher actually uses, without `ALLUSERS=1` and without requiring a machine-wide install.

### Suggested fix

Drop the machine / `ALLUSERS=1` entries from `ArtCraft.CraftLauncher` and keep the user installer, matching the launcher WinGet spec. The dual-scope `ALLUSERS=1` fix belongs on the Craft apps, not on the launcher.

### Environment

```
Windows Package Manager v1.30.320
Windows: Windows.Desktop v10.0.26300.10253
Package: Microsoft.DesktopAppInstaller v1.30.320.0
```

UniGetUI 2027.1.0 also started this update.

### Screenshots and Logs

WinGet log and MSI log from the 0.21.3 attempt are attached.
