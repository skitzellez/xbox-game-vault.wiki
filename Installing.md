You do this once. After that, Game Vault keeps itself up to date (see [Updating](Updating)).

> **The full guide is on our website, step by step and in six languages: [gamevault.fyi/guide](https://gamevault.fyi/guide/).** No computer? [Install with your phone](https://gamevault.fyi/phone/). This page is the short version.

## What you need

- An **Xbox Series X or Series S**. Game Vault is tested on both. The Series S has less memory, so the newest systems ask more of it. The Xbox One family isn't tested.
- A **Microsoft developer account**, for Developer Mode. It's free for individuals when you sign up at [storedeveloper.microsoft.com](https://storedeveloper.microsoft.com). Have a photo ID and your phone ready.
- A **Windows PC**, a **Mac** (beta), a **Linux PC** (beta) or your **phone**, on the same network as the Xbox. Only for the first setup.
- A **USB drive** with your games. FAT32, exFAT and NTFS all work. Wii U games need NTFS.

Game Vault doesn't run in normal (Retail) mode. You can switch the Xbox back to Retail mode at any time, and Game Vault stays installed for when you come back.

## Step 1: Put the Xbox in Developer Mode

1. Make the free developer account at [storedeveloper.microsoft.com](https://storedeveloper.microsoft.com): **Get started for free**, then **Individual developer**.
2. On the Xbox, get the free **Xbox Dev Mode** app from the Microsoft Store and open it. It shows a code.
3. Type that code at [partner.microsoft.com/xboxconfig/devices](https://partner.microsoft.com/xboxconfig/devices) and choose **Agree and activate**.
4. In the Xbox Dev Mode app, choose **Switch and restart**. The Xbox comes back in Developer Mode and opens **Dev Home**.

## Step 2: Turn on the Device Portal

1. In Dev Home, open **Remote Access Settings**.
2. Turn on **Xbox Device Portal** and set a user name and password. Write them down, you'll need them again.
3. Note the console's address (something like `192.168.0.25`).
4. Make sure a profile is signed in on the Xbox.

## Step 3: Run the setup

Download **[GameVault-Setup.zip](https://github.com/skitzellez/xbox-game-vault/releases/latest/download/GameVault-Setup.zip)** and unzip it. It's one download for Windows, Mac and Linux.

| Computer | How to start it |
|---|---|
| **Windows** | Double-click **Install Game Vault**. If Windows warns you, click **More info**, then **Run anyway**. |
| **Mac** (beta) | Double-click **Install Game Vault (Mac)**. If macOS blocks it, see [MAC-SETUP.md](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/MAC-SETUP.md). |
| **Linux** (beta) | Run `bash "./Install Game Vault (Linux).sh"` in the folder. More in [LINUX-SETUP.md](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/LINUX-SETUP.md). |

## What the setup does

| Step | What happens |
|---|---|
| 1. The console | You type the console's address, Device Portal user name and password. |
| 2. What to install | A list with every app ticked. Untick what you don't want. |
| 3. Installing | Game Vault and the emulators go onto the Xbox. It also moves over anything you had in the older RetroArch, XBSX2 or Dolphin apps. |
| 4. BIOS files | If you have BIOS files from your own consoles, give it the folder or drive **on your computer** where they are. You can skip this. |
| 5. Controllers | Sets up the PlayStation 2 controller buttons. |
| 6. Games drives | Only for Wii U games, and only on Windows: it gets a games drive plugged into the PC ready for the Xbox. Nothing on it is erased. |
| 7. Done | A short list of what's left to do on the Xbox. |

The setup also turns on the Dev Home setting that makes new apps start as **Game** instead of **App**. That gives the emulators the full memory they need. It only counts after the Xbox restarts.

## Step 4: First start on the Xbox

1. In Dev Home, check that each new app says **Game** under **App type** (highlight it, press **Menu**, then **View details**). If one says App, change it to Game.
2. Start **Game Vault** and plug in your USB drive.
3. Game Vault asks if it may send problem reports. Saying yes really helps fixes happen. You can turn it off any time in [Options](Options).

That's it. Your games show up by themselves. Next: [Adding Games](Adding-Games).

## Installing by hand

If you'd rather install with the Device Portal yourself, see [DEVELOPER.md](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/DEVELOPER.md).
