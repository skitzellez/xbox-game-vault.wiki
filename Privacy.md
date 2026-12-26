Game Vault has no account of its own (you can sign in with Discord if you want), no ads and no tracking. Here's the short version of what it connects to, and why. The [full list](https://github.com/skitzellez/xbox-game-vault#-privacy-what-game-vault-sends) is on the main page, and the [privacy policy](https://gamevault.fyi/privacy/) is on our website.

| Where | What for | When |
|---|---|---|
| Skitzelles' private report storage | Problem reports: the logs of the games you played (game file name, how it ran, the buttons held, what happened, crash details, the console model) and the emulators' own logs. After a crash, also the last few small pictures of the screen from before it. | **Only if you said yes.** Turn it off any time in **Options > Console > Report Problems**. |
| Game Vault's own server (gamevault.fyi) | Box art, compatibility and per-game fixes, shared graphics data for a few emulators (nothing about you), and the Chat, Daily Challenge, Achievements and Discord sign-in when you use them | Now and then, and when you use those features |
| GameTDB and the libretro thumbnail server | Game names, box art and small preview pictures | When a game is new to the library |
| LaunchBox Games Database (images.launchbox-app.com) | Box art, and a game page's background, logo and screenshots, asked for by picture name (nothing about you) | When a game is new, or the first time you open its page |
| Flashpoint Archive (infinity.flashpointarchive.org) | Pictures for Flash games | When a Flash game without a cover is new |
| ScreenScraper (screenscraper.fr) | Game videos, asked for by the game's name with Game Vault's own app login (no account of yours) | Only when Game videos are on, for the game you stop on, once |
| Microsoft (download.xbox.com) | Box art of Xbox 360 games, asked for by the game's ID | When a 360 game is new |
| xb.live and insignia.live | Online player counts, lobbies and game nights. XB Online sign-in, Xbox Live DLC and mod packs from xb.live. | Now and then for the online counts, and when you sign in or pick DLC or a mod pack |
| RetroAchievements (retroachievements.org) | Your RetroAchievements sign-in, from your phone, then achievements as you play. The password is never kept on the Xbox. | Only after you sign in |
| Your own PC, NAS or cloud | Lists the shared folder and plays or copies games from it. The password stays in the console's password vault, never in a file, a log or a report. | Only for places you added |
| GitHub (raw.githubusercontent.com) | Game name lists, box art and game info lists, Game Vault's own small fixes and notices, the update check, picture settings and patch lists for xemu, and shared shader lists (always the whole set, so they say nothing about your games) | Now and then, at start |

## About reports

- Reports are filed under a code for the console, and only the project's author can read them.
- When you turn reports on, you can give your console a name (any name, or none). It goes with your reports and nowhere else.
- Nothing else on the console or the USB drive is sent: no saves, no game files, no BIOS files.
- Nothing is made or sent while reports are off.

The emulators themselves don't connect to anything unless a game goes online.

The full details are in the Privacy section on the [main page](https://github.com/skitzellez/xbox-game-vault#-privacy-what-game-vault-sends).
