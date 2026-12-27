# FS25 Mod Manager

[![CI](https://github.com/autcir/fs25-mod-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/autcir/fs25-mod-manager/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

Keeps Farming Simulator 25 mods in order on Linux. Turn mods on and off from a page in your browser, without ever moving or deleting the original files.

![The dashboard: mods in the game on the left, mods in the archive on the right](docs/dashboard.webp)

The interface is in Italian. The project is also called AgroDeck FS25.

## What it does

- **Two columns.** On the left the mods the game loads, on the right the ones you keep aside. One button moves a mod from one side to the other.
- **Links, not copies.** An active mod is a symbolic link to your archive. Turning it off removes the link; the `.zip` stays where it is.
- **Stops when the game is open.** No change is applied while Farming Simulator 25 is running.
- **Finds trouble.** Duplicates, mods with problems, categories, tools and prices each have a tab.
- **Prepares a new career.** Map, difficulty, money and mods, with a confirmation before it touches a slot already in use.
- **Searches KingMods offline**, if you have a local SQLite copy of the catalogue. The database is not included.

## Start

You need Python 3.11 or later. There is nothing else to install.

```bash
git clone https://github.com/autcir/fs25-mod-manager.git
cd fs25-mod-manager
make run
```

The page opens at `http://127.0.0.1:8025` and answers only on your computer. The repository ships the list of the author's mods as an example: `make scan-fast` replaces it with yours.

`make help` lists every command. With Docker: check the folders in `docker-compose.yml`, then `docker compose up -d`.

## Your folders

Without any setting, the program looks for the game under Steam and Proton, Flatpak Steam included. If yours is elsewhere:

```bash
cp data/config.example.json data/config.json
```

| Key in `data/config.json` | Environment variable | What it is |
| --- | --- | --- |
| `active_game_dir` | `FS25_MODS_DIR` | the folder the game reads mods from |
| `archive_dir` | `FS25_ARCHIVE_DIR` | where you keep all your mods |
| `wine_game_root` | `FS25_WINE_DOCS` | the game profile, with the savegames |
| `game_launcher` | `FS25_LAUNCHER` | the script that starts the game |
| `kingmods_db` | `FS25_KINGMODS_DB` | the local KingMods database |
| `backup_disco` | `FS25_BACKUP_DISK` | the drive for the backups |

An environment variable wins over the file. The game folder and the archive must be two different folders: if they are the same, the program stops and touches nothing.

## Tests

```bash
make test
```

They work only in temporary folders. They check that no archive file is lost, that paths like `../` are refused, and that a savegame is not overwritten without a confirmation.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). For a security problem, [SECURITY.md](SECURITY.md).

Not affiliated with GIANTS Software or KingMods. Released under the [MIT licence](LICENSE).
