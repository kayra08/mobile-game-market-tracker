# Desktop Excel sync

**Schedule:** 11:13, 16:13 and 21:13 (Europe/Istanbul) · **Runs on:** the user's own computer (only while it and the Claude desktop app are on)

Keeps a local `.xlsx` copy of the data sheet on the desktop.

1. **Quick check:** compare the sheet's current revision with the revision stored in the file's `Info` tab. If they match, stop without writing anything. Running three times a day means an update missed while the computer was off is made at the next run.
2. **Data:** the sheet is append-only, so only rows missing from the file are appended. The last 3 days are re-checked against the sheet.
3. **Reports and Sources:** rewritten in full on every update.
4. **Info tab:** last update time, source link, row and report counts, sheet revision.
5. **Safe writes:** if the user has edited the file or it is open in Excel, the task never overwrites it; it writes a separate "(current)" copy next to it instead.

The task only reads the sheet; it never writes to it.
