The published Windows PATH truncation page still tells readers that Explorer truncates or drops User PATH around 2,047 characters. Pathman and Explorer PATH Fix now treat 4,094 as the combined Machine+User Explorer cliff, 2,047 as the per-value Environment Variables dialog limit, and 1,024 as the `setx` write limit.

https://docs.devcentr.org/general-knowledge/reference/windows-path-truncation/ currently says Explorer / legacy shell rebuild fails at **~2,047 characters**, and the permanent-remediation section says to bring both User PATH and combined PATH back under 2,047. The source page is `docs/modules/ROOT/pages/reference/windows-path-truncation.adoc`.

On this PC, combined PATH was 3857. A fresh process inherited the full 3857 with 0 entries dropped, which would not happen if Explorer still dropped User PATH at 2,047. User PATH was 2577, already past the dialog limit, while combined stayed under 4094. Pathman GUI's 94% meter is `combinedLen / 4094`.

Please update the page, table, diagram alt text, and remediation steps so 1024, 2047, and 4094 are named as different limits. Keep 2047 for the legacy UI / overflow threshold. Use 4094 for the Explorer combined drop that [winget-cli#6606](https://github.com/microsoft/winget-cli/issues/6606) and Pathman already document.
