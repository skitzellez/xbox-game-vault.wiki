## Common problems

**Games stop after a few seconds or run very slowly**
The app is probably set as **App** instead of **Game**. In Dev Home, highlight it, press **Menu**, then **View details**, and set **App type** to **Game**. Do the same for each emulator, then start Game Vault again.

**"No emulator for this system yet" or "not on this console yet"**
That system's emulator isn't installed. Press **RT** to add it with your phone, or run the PC setup again. Installed it already? Open it once from Dev Home, then come back.

**The same update keeps showing up**
Start that app once from Game Vault so the Xbox can finish the update. If it still shows, run the PC setup once. It finishes the update for every app.

**A game needs a BIOS**
The game's page says which file it needs. Put it in `Game Vault\bios` on your USB drive. See [BIOS Files](BIOS-Files).

**RetroArch ignores the game**
RetroArch may still be open from last time. Open it from Home, choose **Quit**, then try again.

**An Xbox game says the disc is dirty or damaged**
Open the game's page and use **Fresh cache** under Game Settings.

**Wii U games don't start**
Wii U games need an **NTFS** drive. If Game Vault says Cemu can't read your drive, plug it into your PC and run the setup once. It fixes the drive without erasing anything.

**"Your USB drive is almost full" or "does not take new files"**
Games may not be able to save. Make some room, and check the drive isn't write-protected. If Game Vault says the drive is having trouble reading or writing, copy your games to another drive soon. Drives that start doing that often fail.

**"The console's storage is almost full"**
Open **Options > Console > Console space** and remove what you don't need. See [Saves and Storage](Saves-and-Storage).

**A network game won't start**
Check that the PC or NAS is on, on the same network, and that Windows calls the network **Private**. See [Network Games](Network-Games).

**A game stopped**
Game Vault offers to take you back to where you were. If it stops again, start it fresh from the library.

**The emulator closed right after the game started**
If Game Vault says its own build of that emulator works better, run the PC setup to add it.

## Sending a report

Reports are how most fixes happen.

**Automatic reports.** The first time Game Vault starts, it asks if it may send problem reports. If you said yes, the logs of the games you played are sent by themselves after you play. Nothing else to do. You can turn it on or off in **Options > Console > Problem reports**.

**Right now.** Just had a problem? **Options > Console > Troubleshooting > Send a problem report now** sends the logs of your last games straight away.

**By hand.** Everything is in `Game Vault\logs` on your USB drive. Send the file for the game you were playing:

| File | What's in it |
|---|---|
| `Xbox - <game>.txt` | The last session of that Xbox game: how long you played, how it ran, what happened and how it ended |
| `Xbox - <game> screens` | Small pictures of the screen from that session |
| `retroarch.log`, `PS2 (XBSX2) - last session.txt` | The other systems |
| `Game Vault.txt` | Game Vault itself |

Send the log before you play that game again, because each new session replaces the last one.

## Where to ask

- [Game Vault Discord](https://discord.gg/RmhhWgguvw): quick help with setup, games and BIOS files
- [GitHub Issues](https://github.com/skitzellez/xbox-game-vault/issues/new): attach your log

Please don't take problems with our builds to the original emulator teams. They don't make or support them.
