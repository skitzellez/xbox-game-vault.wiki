## The short version

Put your games on a USB drive, plug it into the Xbox, and Game Vault finds them. Any folders, any names. FAT32, exFAT and NTFS all work, with no formatting or permissions to set.

For the best results, put each system's games in a folder named after it, like `PS2`, `GameCube` or `SNES`. Some file types are shared by several systems (`.bin` or `.dsk`, for example), and the folder name tells Game Vault which one you mean.

Game Vault reads the files themselves, so a PlayStation 2 game is never mixed up with a PlayStation one. Names, box art and preview clips fill in by themselves.

> **Wii U:** Wii U games need an **NTFS** drive. On exFAT or FAT32, Game Vault tells you so. If it says Cemu can't read your drive, run the PC setup once with the drive plugged into the PC. It fixes the drive without erasing anything.

## Zipped and packed games

| Kind | How it plays |
|---|---|
| Cartridge ROMs in `.zip` or `.7z` | Straight from the archive. Nothing is unpacked. |
| Disc games and Xbox 360 arcade games in `.7z` or `.rar` | Unpacked once onto the console the first time you play, then they start right away. `.rar` unpacks a lot faster than `.7z`. |
| `.chd` | Plays as it is. The smallest form for CD games. |
| Arcade sets | Keep the `.zip` name unchanged (like `sf2.zip`), with the BIOS sets they need (like `neogeo.zip` or `naomi.zip`) in the same folder. |

Unpacked copies stay on the console until the space is needed for another game. The archive on your drive is never changed.

## Special cases

| Games | What to know |
|---|---|
| Original Xbox | ISO (XISO), full disc dumps, and unpacked game folders (a folder with `default.xbe` in it) all play as they are. |
| Xbox 360 | ISO, ZAR, Games on Demand (GOD), and Xbox Live Arcade games. Your own title updates and DLC go on the USB drive too (see [Game Page](Game-Page)). |
| PlayStation 3 | Game folders, ISO and `.pkg` packages. A package installs itself on its first start. |
| PS Vita | `.vpk` files and unpacked game folders. |
| GameCube and Wii | ISO, RVZ, WBFS and the other Dolphin formats. WiiWare and Virtual Console `.wad` files install into Dolphin's Wii memory on their first start. |
| Wii mods | Put a Riivolution mod folder or a Dolphin mod file (`.json`) next to its game. It shows up as its own game. |
| Wii U | Game folders and WUD/WUX disc images. Updates and add-ons in Cemu's own folders are not listed as games. |
| Dreamcast | GDI (keep the track files next to it), CDI and CHD. |
| DOS | Pick the game's program in DOSBox Pure's menu the first time and set it as the default. |
| Flash | `.swf` files. They get their pictures from the Flashpoint Archive. |
| Pinball tables | `.vpx` tables in a `Pinball` folder. Table downloads (`.zip`) there unpack themselves. A table of a real machine also needs that machine's ROM (`.zip`) in a `pinmame\roms` folder next to the table. |

## Game discs in the Xbox drive

PlayStation and PlayStation 2 discs you own play straight from the Series X disc drive. Put one in and press **View** on the library screen, or open **Options > Library > Disc in the drive**.

You can play from the disc, or copy it to your USB drive once. A copy loads faster and doesn't need the disc in the drive.

- **Original Xbox discs** can't be read by the Series X|S drive, it only sees a small video part. Copy them on a PC with a drive that reads Xbox discs, or from a modded Xbox, then play from the USB drive.
- **PlayStation 1 discs** play from the drive, but they can't be copied yet.
- **Movie discs** (DVD and Blu-ray) are copy-protected, so Game Vault doesn't play them. Microsoft's Blu-ray Player app does, in Retail mode.
- If the Xbox shows an error when you put a disc in, Game Vault shows you how to turn off the Xbox setting that causes it.

## More ways to get games onto the Xbox

- **Play from your PC, NAS or cloud:** see [Network Games](Network-Games).
- **Send games from your phone:** Options > Library > Send games from your phone. Scan the code and pick the files.
- **Copy from your PC over the network:** Options > Console > PC file access.
- **Free games:** the FREE GAMES tab has freeware and shareware you can download right on the Xbox.
- **Native ports:** games rebuilt as their own Xbox apps get a NATIVE PORTS shelf. Open a new port once from Dev Home and it shows up. Choose which apps show in Options > Library > Native ports.

## Looking again

Game Vault searches when it starts and when you plug in a drive. To search by hand, use **Options > Library > Search for games**. You can change when it searches, and leave out systems you don't want, in **Options > Library > Search & box art**.
