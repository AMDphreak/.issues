A later read splits the limits that the Home meter and `pathman status` still mix.

On this PC, combined PATH was 3857 / 4094 (94%). User PATH 2577 is already past the 2047 Environment Variables dialog limit. `setx` is a separate 1024 write limit. `pathman status` and Explorer PATH Fix health still title that as `LEGACY_2047_UI_RISK` / "Windows UI/setx limit" while also printing Combined.

The shim Alert uses 1-based positions (`shimBaseIdx + 1`). When the base shim was at index 1, the warning said position #2.

The published page https://docs.devcentr.org/general-knowledge/reference/windows-path-truncation/ still describes Explorer as a ~2,047-character cliff. Pathman 0.6.0 and the Explorer hook treat 4,094 as the combined Explorer drop.
