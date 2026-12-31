External Windows builds using the latest `winget` package for Windows 11 SDK `10.0.28000` (`10.0.28000.3231`) fail to compile `ui/gfx/color_space_win.cc` with `/WX` (`-Werror,-Wswitch`) because `dxgicommon.h` in `10.0.28000.3231` added two new `DXGI_COLOR_SPACE_TYPE` enum values that Chromium's switch statement does not handle yet.

## Environment

- Chromium `162.0.8251.0` (`07b4f15336dd6aaa5ead1aaf4f545eaeb14e61b1`)
- `DEPOT_TOOLS_WIN_TOOLCHAIN=0`, VS 2022 Community `17.14.47`
- `Microsoft.WindowsSDK.10.0.28000` version `10.0.28000.3231` (installed via `winget`)
- Note: `docs/windows_build_instructions.md` references `10.0.28000.2270`.

## New enum values in `C:\Program Files (x86)\Windows Kits\10\Include\10.0.28000.0\shared\dxgicommon.h`

```cpp
DXGI_COLOR_SPACE_RGB_FULL_G22EXT_NONE_P709          = 26,
DXGI_COLOR_SPACE_RGB_FULL_G22_NONE_P3               = 27,
```

## Build error

```text
../../ui/gfx/color_space_win.cc(325,11): error: enumeration values 'DXGI_COLOR_SPACE_RGB_FULL_G22EXT_NONE_P709' and 'DXGI_COLOR_SPACE_RGB_FULL_G22_NONE_P3' not handled in switch [-Werror,-Wswitch]
  325 |   switch (dxgi_color_space) {
      |           ^~~~~~~~~~~~~~~~
1 error generated.
```

## Workaround

Passing `treat_warnings_as_errors=false` in GN args avoids `/WX` failures on external SDK `10.0.28000.3231` builds without modifying Chromium source.
