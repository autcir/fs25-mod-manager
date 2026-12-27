# Contributing

One rule comes before the others: **no change may lose a mod or a savegame.**

1. Turning a mod off removes its symbolic link, never the file in the archive.
2. Every operation on files refuses paths that leave the expected folder.
3. Nothing is written while the game is running, and a savegame slot in use needs a confirmation.

## How to work

Open a branch from `dev`, run `make run` to see the page, then before the pull request:

```bash
node --check assets/app.js
python3 -m py_compile server.py config.py scan_mods.py backup_mods.py
make test
```

A fix comes with a test that fails without it. Pull requests go to `dev`.
