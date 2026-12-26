The Pathman GUI headroom meter treats one combined PATH length as the whole story, and the tags under it do not open the matching lists.

The meter shows `combinedLen / 4094` and a percent of that cliff (`gui/source/app_ui.d`). On this PC that read 3857 / 4094 (94%), while User PATH was already 2577 characters, past the legacy 2047 UI/`setx` limit. System and User should be shown separately, and 1024 / 2047 / 4094 should be named as different limits.

The badges (`N dropped`, `N past cutoff`, `N duplicates`) are not clickable. They should open the PATH page filtered to that set.

The warning Alert for "Shim folder isn't at the front" draws a left accent that overlaps the card edge instead of sitting inside the rounded border.
