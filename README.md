# Arete Pro

Learning outcomes assessment in the Taejae Learning Suite (Paideia): course, program and institution results from confirmed rubric ratings.

This branch (google-migration) moves Arete off Supabase: sign-in is Google (Firebase Auth, the suite's project), and every read and write goes through the Paideia Gateway (Apps Script) over the "Arete Data" and "Paideia Data" spreadsheets. The access rules and functions that were Postgres policies are in `C:\paideia\gateway\src\33_arete.js`. It is served at paideia.web.app/arete/ (`C:\paideia\hosting`). `demo.html` is the same pages on generated sample data, held in memory.

## Build

`index.html` is generated. Edit the pages in `src/pages/` (one file per screen) or the shell in `src/shell.html`, then run:

```
python -I src/build_app.py src/pages .
```
