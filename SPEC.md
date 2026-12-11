# Photo Date Modifier specification

| Implemented behavior | Acceptance |
|---|---|
| Update EXIF DateTime, DateTimeOriginal and DateTimeDigitized; accept a full date or year only. | Fixtures verify nested EXIF and preservation of untouched date/time components. |
| Update file modification time and, on Windows, creation time. | Check filesystem timestamps and targeted Windows tests. |
| Process one supported image or immediate files in a folder. | A fixture containing a subfolder confirms non-recursive scope and reports progress. |

Selected images are modified in place. Use copies for verification.
