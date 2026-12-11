# Plan

| Order | Task | Depends on | Verification |
|---|---|---|---|
| 1 | Document date semantics and in-place processing. | — | Compare `SPEC.md` with CLI and tests. |
| 2 | Check EXIF and timestamp regressions after changes. | — | Run `python -m unittest discover -s tests -v`. |
| 3 | Check a disposable batch on Windows if file-writing logic changes. | 2 | Read EXIF/filesystem dates back; subfolder remains untouched. |

Independent: 1 and 2. No new behavior is scheduled.
