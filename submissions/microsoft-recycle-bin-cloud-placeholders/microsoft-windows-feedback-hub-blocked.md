---
title: Emptying Recycle Bin silently leaves detached OneDrive Cloud Files placeholder folders (0 bytes in Disk Cleanup, S_OK returned)
repository: microsoft/windows-feedback-hub
issue_number: unfiled
url: none
submitted: 2026-12-31
status: blocked
blocked_reason: manual_feedback_hub_ui_required
---

Microsoft has no public GitHub issue tracker for `SHEmptyRecycleBinW`, `IFileOperation`, Disk Cleanup (`cleanmgr.exe`), or `cldflt.sys` — Windows OS bugs must be submitted through the Windows **Feedback Hub** app.

To open Feedback Hub pre-filled with the title, run:

```powershell
Start-Process "feedback-hub:?contextid=bugreport&category=Files,%20Folders,%20and%20Online%20Storage&title=Emptying%20Recycle%20Bin%20silently%20leaves%20detached%20OneDrive%20Cloud%20Files%20placeholder%20folders%20(0%20bytes%20in%20Disk%20Cleanup)"
```

Then paste the body from `issue.md` and attach the two screenshots in `Z:\code\github.com\AMDphreak\.issues\images\rustyfiles-recycle-bin-empty-stuck\`.
