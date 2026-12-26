---
title: Pathman GUI helper icons look pixelated
repository: dev-centr/pathman
issue_number: 5
url: https://github.com/dev-centr/pathman/issues/5
submitted: 2026-12-25
status: submitted
media: attach
---

The Install Helper button icon on Pathman Home looks pixelated, and the Explorer PATH Fix Helper shield next to the card title looks the same way, just a bit less bad.

This is the installed Pathman GUI 0.6.0 (`pathman-gui.exe` from 2026-12-23). That build is still on DUI 0.3.0 and dew 0.1.24. Current Pathman `main` already pins DUI 0.7.1 and dew 0.1.25, but the GUI sources under `gui/` have not changed since the installed build, and the running app is not using DUI's current SVG or font startup path.

## What I see

On Windows 11 at 96 DPI, Home shows:

- Explorer PATH Fix Helper card icon: Lucide `shield-check`, drawn at 20px
- Install Helper button icon: Lucide `shield-plus`, drawn at DUI `IconLabelButton`'s default 14px

Both are 24-viewBox stroke icons. At those sizes the strokes stair-step and the plus/check marks look chunky. The 14px button icon is worse because the same shield is squeezed smaller.

![Pathman Home with the helper card](https://github.com/user-attachments/assets/6601b723-5908-44ee-9aad-65a852aed016)

![Helper card close-up](https://github.com/user-attachments/assets/6663ddf2-7ac7-414f-831f-2e0c1b8816e6)

![Install Helper shield-plus at 10x](https://github.com/user-attachments/assets/31552fd9-ffcc-40e0-a0fd-77bc198195bd)

![Helper card shield-check at 10x](https://github.com/user-attachments/assets/16d0c192-726f-457d-8783-546fd5866553)

## Cause

Pathman parses the Lucide SVGs to vectors, then paints them with its own `gui/source/win32_host.d` GDI backend:

- `PathStroke` goes through `drawPathStrokeAA` / `drawLineAA`, which blends in 8-bit sRGB with no gamma
- `PathFill` uses aliased GDI `Polygon`
- the host never reads `renderPolicy`

DUI Demo's current Win32 host paints the same display-list paths with `dew.raster` (`blendPixelGamma`) and, at startup, calls `loadDuiDefaultFonts()` and `loadAndApplyDuiEngineDefaults()`. Pathman `gui_main.d` only calls `installGdiTextMeasure()`. It does not load Google Sans, and it does not apply `%LOCALAPPDATA%\DevCentr\dui\defaults-v0.1.kdl`.

There is a second, smaller SVG problem in dew: `parseSvgIcon` skips the root `<svg>` tag and does not inherit `stroke-width="2"`. Lucide paths then keep dew's default stroke of 1.85.

A DUI version bump, rebuild, and reinstall will not fix this by itself. Pathman still needs to adopt the current DUI host startup and `dew.raster` SVG paint path. dew also needs to inherit root SVG stroke attributes.

## Expected

Helper icons should look like the same Lucide strokes in a current DUI window: smooth at 14px and 20px, with the shared DUI font and vector defaults applied.

## Tried

- Captured the live installed 0.6.0 window and a headless Home screenshot
- Compared Pathman `gui/source/win32_host.d` with DUI 0.7.1 Demo `win32_host.d`
- Confirmed Pathman source does not call `loadDuiDefaultFonts` or `loadAndApplyDuiEngineDefaults`

Not tried: a rebuilt Pathman GUI against DUI 0.7.1. The GUI host code that paints these icons is unchanged from the installed build.
