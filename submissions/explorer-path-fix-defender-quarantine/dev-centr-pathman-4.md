---
title: Windows Defender quarantined explorer-path-fix.exe as Behavior:Win32/Execution.A!ml
repository: dev-centr/pathman
issue_number: 4
url: https://github.com/dev-centr/pathman/issues/4
submitted: 2026-12-25
status: submitted
media: none
---

Windows Defender quarantined Explorer PATH Fix 0.6.0 on this PC as `Behavior:Win32/Execution.A!ml`. The helper exe is gone, the logon task is gone, and the Explorer 4,094-character hook is no longer installed. The hook DLL, `osh-shim.exe`, and the uninstaller were left behind.

On 2026-12-23 at 3:11 AM, Defender recorded threat ID 2147735815 against `C:\Users\rjamd\AppData\Local\Programs\DevCentr\ExplorerPathFix\explorer-path-fix.exe`. Remediation succeeded. Detection resources also listed `\Desktop-Tooling\ExplorerPathFix` and the uninstall registry key. `DidThreatExecute` is True because the helper had already been running. The exe and the scheduled task are still missing after that quarantine. Combined PATH on this PC is currently 3857 characters, under the 4094 Explorer cliff, but the helper is the piece that keeps Explorer from dropping User PATH later.

The Explorer PATH Fix package is unsigned. The DLL injects into `explorer.exe` with `SetWindowsHookEx`, and the helper registers a logon task. That is the intended design, and it is also a shape Defender's behavior model flags on a new unsigned binary.

Please code-sign Explorer PATH Fix, submit the current helper to Microsoft as a false positive, and give install/health a clear "exe missing after quarantine" state so Pathman GUI can tell the user the hook is gone instead of leaving a half-installed folder.
