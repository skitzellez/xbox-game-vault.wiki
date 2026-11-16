# Reporting a Problem

## The easy way: turn on reports

The first time Game Vault starts, it asks if it may send problem reports. Say **yes** and the logs of your sessions are sent by themselves after you play. Nothing else to do. Turn it on or off any time with **Menu**.

You can give your console a name when you turn reports on, so its reports are easy to tell apart.

## By hand

[Open an issue](https://github.com/skitzellez/xbox-game-vault/issues/new) or post on the [Discord](https://discord.gg/RmhhWgguvw), and attach the log from **`Game Vault\logs`** on your USB drive:

| File | What's in it |
|---|---|
| `Xbox - <game>.txt` | The last session of that Xbox game: how long, how fast, what happened and how it ended |
| `retroarch.log`, `PS2 (XBSX2) - last session.txt` | The other systems |
| `Game Vault.txt` | Game Vault itself |

**Tip:** send the log before you play that game again. Each new session replaces the last one.

## What gets sent (privacy)

Game Vault has **no account, no ads and no tracking**. Reports are only sent if you said yes, and only the project's author can read them. They hold the session logs (game file name, speed, memory, buttons held, what happened, crash details, console model). No saves, game files or BIOS files are ever sent.

The full list of everything Game Vault connects to is in the [README's Privacy section](https://github.com/skitzellez/xbox-game-vault#-privacy-what-game-vault-sends).
