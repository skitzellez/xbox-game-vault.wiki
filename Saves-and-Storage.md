## The Game Vault folder on your USB drive

Everything you'd hate to lose is in one folder on your games drive, called `Game Vault`.

| Folder | What's in it |
|---|---|
| `bios` | BIOS files for every system. Put new ones here. |
| `saves` | Save files, PlayStation memory cards included |
| `memory cards` | PlayStation 2 memory cards |
| `states` | Save states |
| `xbox` | A copy of the original Xbox hard disk, where Xbox games save (exFAT and NTFS drives) |
| `logs` | A log for each game you played, for problem reports |
| `older saves` | A save that was replaced by a newer copy from the console |
| `box art` | Covers and game page pictures, so they don't download again after a reinstall or on another console |

## The silent backup

The console keeps its own copy of your BIOS files, saves, memory cards and the newest save state of each game. If you lose the stick, copy your games onto a new one and start Game Vault. The rest comes back by itself.

It's still a good idea to copy the `Game Vault` folder to a PC now and then, in case the stick and the console are both lost.

## Managing saves

**Options > Saves & play > Saves** lists every game's saves.

- **X** backs up every save of that game to the USB drive.
- **Y** puts a backup back.
- **A** deletes one save.

## Save sync

**Options > Saves & play > Save sync** keeps your `saves` and `memory cards` the same as a folder on your PC or NAS. From there they can go on to an Android handheld too (ARMSX2, RetroArch). If a save changed in both places, the newer one is kept.

Set up [Network Games](Network-Games) first. The full guide is in [SAVE-SYNC.md](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/SAVE-SYNC.md).

## Continue on your phone

With **Game Vault for Android**, you can stop a game on the Xbox and pick it up on your phone, and back. Scan the code in **Options > Saves & play > Continue on your phone** once to link them.

Game Boy Advance and Genesis / Mega Drive games carry over to the exact spot. Every RetroArch system carries over its in-game saves.

## Console space

The console has its own storage for every app's saves and data. When it's full, games can't save. **Options > Console > Console space** shows what's using it and lets you remove what you don't need.

| Kind | Can it go? |
|---|---|
| Network game copies and unpacked games | Safe to remove. They copy or unpack again the next time you play them. |
| Logs and free games | Safe to remove. Free games download again when you play them. |
| Old Xbox hard disk (from Start this Xbox fresh) | Can be removed, but it has your saves from before then |
| Xbox hard disk | Kept. It has your Xbox saves and online sign-in. |

If it's still full, remove Dev Mode apps you don't use in Dev Home. Their files are kept on the same storage.

## Console Dev storage

Game Vault searches every drive, including the console's own **Dev storage**. Games you put there show up like games on a USB drive.

- Dev storage starts at 5 GB.
- **Changing its size in Dev Home erases everything on it**, your installed apps included. So does a Dev Mode reset. Keep a copy of anything you put there, and use a USB drive for your games instead of making Dev storage bigger.
