---
title: Pinned tray icons survive dynamic icon ids and app updates
repository: gelenmedya/rustyfiles
pull_number: 7452
url: https://github.com/gelenmedya/rustyfiles/pull/7452
submitted: 2026-12-28
status: submitted
media: none
---

## Summary
Hi! Apps that pick a new tray icon `uID` on restart (like f.lux and Medal) or update into a new versioned directory (like Squirrel/Velopack `app-<ver>` or MSIX `WindowsApps\<pkg>`) lose their pinned spot in `tray-order.json` and fall back into the hidden-icons overflow panel.

On my PC running 1.3.5, `%APPDATA%\rustyfiles\tray-order.json` ended up accumulating duplicate entries for the same single-icon app (e.g. `flux.exe|51041336` and `flux.exe|56218888`, while Windows `NotifyIconSettings` also held `44472912` and `48157896`; `medal.exe|3` and `medal.exe|4`), alongside versioned paths like `...\google\gemini\app-1.24.1\geminiapplauncher.exe|1` and `...\windowsapps\21090paddyxu.quicklook_4.6.0.0_neutral__egxr34yet59cg\package\quicklook.exe|1`.

This PR adds a pure fallback matcher in `crates/rf-win/src/dock/tray_order.rs`:

- Adds `program_family` to normalize `exe:<path>|<uid>` ids (stripping `|<uid>`, normalizing `app-<ver>` segments to `app-*`, and collapsing 5-part MSIX `Name_Ver_Arch_Res_PubId` folders directly under `windowsapps\` to `Name_PubId`). GUID ids and pathless `exe:|<uid>` ids are left unchanged.
- In `TrayOrder::arrange`, an unknown live icon inherits the rank and strip/hidden placement of an absent stored entry from the same `program_family`, **only** when that family has exactly one live icon in the current snapshot (so multi-icon apps never conflate two icons).
- In `TrayOrder::reorder`, moving a single-icon app's migrated id prunes stale absent entries from that same family so `tray-order.json` does not accumulate dead duplicates.

## How it was tested
- Windows 11 (local dev build via `scripts\cargo-guard.cmd`):
  - `scripts\cargo-guard.cmd test -p rf-win dock::tray_order` — 26 passed, 0 failed (including 5 new unit tests covering dynamic `uID` staying shown, staying hidden, multi-icon safety guard, `app-<ver>` and MSIX folder updates, and pruning stale absent `uID` on reorder).
  - `scripts\cargo-guard.cmd test -p rf-app dock::tray_strip` — 23 passed, 0 failed.

## Not tested
- Not tested live on a restarted f.lux/MSIX update in the Dock window (unit-tested the pure `TrayOrder` logic only).
- Not tested on Windows 10 or ARM64.

## Update notes
Pinned tray icons stay on the Dock when an app changes its icon ID or updates to a new versioned folder.
