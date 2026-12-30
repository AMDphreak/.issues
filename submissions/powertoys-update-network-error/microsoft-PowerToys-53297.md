---
title: Update fails with generic "Network error" and hides already-downloaded update
repository: microsoft/PowerToys
issue_number: 53297
url: https://github.com/microsoft/PowerToys/issues/53297
submitted: 2026-12-30
status: submitted
media: attach
---

PowerToys `0.103.3551` already detected and downloaded `v0.103.3622` and prompted to update, yet trying to update failed repeatedly with a generic `"Network error. Please try again later"` even though internet access was working normally. This both misreports non-network / GitHub API failures without logging diagnostics and hides the already-downloaded installer on disk.

### Microsoft PowerToys version and release channel

0.103.3551 (Stable)

### Installation method

PowerToys auto-update

### Area(s) with issue?

General, Settings, Installer

### Steps to reproduce

1. Receive the PowerToys notification that an update (`v0.103.3622`) is available (installer already auto-downloaded to `%LOCALAPPDATA%\Microsoft\PowerToys\Updates\powertoysusersetup-0.103.3622.0-x64.exe`, 315,682,184 bytes, at 11:21 PM).
2. Click the notification / open the PowerToys Settings update page and click Update / **Check for updates**.
3. Repeat multiple times while internet connectivity and `github.com` work normally in the browser.

### ✔️ Expected Behavior

- PowerToys should install the already-downloaded `v0.103.3622` installer rather than losing `readyToInstall` state when a subsequent GitHub API check fails.
- When `get_github_version_info_async()` fails (e.g., HTTP 403 rate limit or other non-2xx/exception), PowerToys should log the actual HTTP status code / HRESULT / exception and surface an accurate error instead of a blanket `"Network error. Please try again later"`.

### ❌ Actual Behavior

![PowerToys Settings showing "Network error. Please try again later" with "Last checked: Yesterday at 11:21 PM" and a "Check for updates" button](https://github.com/user-attachments/assets/4a0ef19b-e194-4c7c-aa1a-6c38de6b3956)

#### Local logs & state

`RunnerLogs/runner-log_2026-12-29.log` (update discovered and downloaded successfully):

```text
[2026-12-29 23:21:01.451239] [p-15628] [t-253080] [info] Found user-level PowerToys bundle via BundleUpgradeCode in HKCU
[2026-12-29 23:21:01.453010] [p-15628] [t-34052] [trace] Discovered new version v0.103.3622
[2026-12-29 23:21:01.456704] [p-15628] [t-34052] [trace] Downloading installer for a new version
[2026-12-29 23:21:09.220707] [p-15628] [t-53640] [info] set_tray_icon_update_available: update_available=true
```

`RunnerLogs/runner-log_2026-12-30.log` (five consecutive checks fail in 36–210 ms):

```text
[2026-12-30 02:37:26.345551] [p-15628] [t-166180] [trace] Check for updates callback invoked
[2026-12-30 02:37:26.555006] [p-15628] [t-166180] [error] Couldn't obtain version info from github: Network error
[2026-12-30 02:37:28.354680] [p-15628] [t-75332] [trace] Check for updates callback invoked
[2026-12-30 02:37:28.391374] [p-15628] [t-75332] [error] Couldn't obtain version info from github: Network error
[2026-12-30 02:37:29.076005] [p-15628] [t-158148] [trace] Check for updates callback invoked
[2026-12-30 02:37:29.112791] [p-15628] [t-158148] [error] Couldn't obtain version info from github: Network error
[2026-12-30 02:37:32.999573] [p-15628] [t-172884] [trace] Check for updates callback invoked
[2026-12-30 02:37:33.037465] [p-15628] [t-172884] [error] Couldn't obtain version info from github: Network error
[2026-12-30 02:37:42.118160] [p-15628] [t-96456] [trace] Check for updates callback invoked
[2026-12-30 02:37:42.157629] [p-15628] [t-96456] [error] Couldn't obtain version info from github: Network error
```

`UpdateState.json` (error state set while the downloaded installer is still recorded and present on disk):

```json
{
  "githubUpdateLastCheckedDate": "1798608061",
  "releasePageUrl": "https://github.com/microsoft/PowerToys/releases/tag/v0.103.3622",
  "state": 4,
  "downloadedInstallerFilename": "powertoysusersetup-0.103.3622.0-x64.exe",
  "isPrerelease": false,
  "updateStateFileVersion": "v0.103.3551"
}
```

Six minutes later (~02:43 AM), both `curl` and WinRT `Windows.Web.Http.HttpClient` using PowerToys' exact `User-Agent` returned `200 OK` from `https://api.github.com/repos/microsoft/PowerToys/releases/latest` in 44 ms (consistent with a transient GitHub API error or unauthenticated 60 req/hr rate-limit window resetting).

#### Code root cause (commit `3f1f71a756d6d266ae296989dc00d2208ab79870`)

1. **`src/common/updating/updating.cpp` (`get_github_version_info_async`):** Wraps `client.request(...)`, `EnsureSuccessStatusCode()`, JSON parsing, and `extract_installer_asset_download_info()` in a blanket `catch (...) {}` that unconditionally returns `std::unexpected(NETWORK_ERROR)` (`L"Network error"`) without logging any HTTP status code, HRESULT, or exception detail.
2. **`src/runner/UpdateUtils.cpp` (`CheckForUpdatesCallback`) & `UpdateViewModel.cs`:** On `!new_version_info`, unconditionally overwrites `state.state = UpdateState::networkError` (`4`) even when `downloadedInstallerFilename` (`powertoysusersetup-0.103.3622.0-x64.exe`) is already downloaded on disk — hiding **Install now** in Settings and replacing it with `"Network error. Please try again later"` and **Check for updates**.

#### Related issue

- #23654 (auto-closed on 2026-12-22 after backlog triage asked whether `"Network error. Please try again later"` still reproduces on current PowerToys versions).

### Additional Information

- OS Version: Microsoft Windows NT 10.0.26300.0
- .NET Version: .NET 11.0.0
- PowerToys is running as user (non-elevated)
- Install scope: per user
- Version channel: stable
- Source commit: 3f1f71a756d6d266ae296989dc00d2208ab79870
- Operating System Language: English (United States)
- System locale: en-US
- Windows proxy: disabled (`ProxyEnable = 0`)
- Auto-download updates: enabled; Include prerelease updates: false
