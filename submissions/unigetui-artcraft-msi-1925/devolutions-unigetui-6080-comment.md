---
title: UniGetUI 6080 follow-up on Unity Hub, history mismatch, and hash-wait UI
repository: Devolutions/UniGetUI
issue_number: 6080
url: https://github.com/Devolutions/UniGetUI/issues/6080#issuecomment-8084905970
submitted: 2026-12-25
status: submitted
media: none
---

A later check on the same 25 Dec batch:

Unity Hub was offered as `< 4.0.3.65535 -> 4.0.4.65535`. UniGetUI ran `winget update --id "Unity.UnityHub"` and winget returned `0x8A15002B` / "No available upgrade found." The installed Hub MSIX is still 4.0.2. That is a WinGet matching miss, and UniGetUI should not keep offering it as a normal update after that error.

HandBrake 1.12.0 and LibreOffice 26.8.4.1 are installed now. UniGetUI history still records those updates as failed with `0x80070020` after Cancel all at 21:13:20. The first elevated winget processes kept going and finished later.

The cards also sit on "Successfully verified installer hash" while winget is waiting to start the installer. Hash is already done at that point. A "waiting for another install" line would match what the logs show.

ArtCraft Launcher is still 0.19.2. The 0.21.3 manifest still passes `ALLUSERS=1` on a machine entry, and this update ran with `RanElevated: false`.
