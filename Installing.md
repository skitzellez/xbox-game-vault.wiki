You do this once. After that, Game Vault keeps itself up to date (see [Updating](Updating)).

## What you need

- An **Xbox Series X or Series S**. The Series X is where Game Vault is built and tested. The Series S works too, but it has less memory and a slower GPU, so the newest systems ask more of it. The Xbox One family isn't tested and is likely too slow.
- **Developer Mode** on that Xbox. It needs a Microsoft Partner Center developer account, which costs a one-time fee. Microsoft's guide: [Xbox Developer Mode activation](https://learn.microsoft.com/windows/uwp/xbox-apps/devkit-activation).
- A **Windows PC** (or a **Mac**, in beta) on the same network as the Xbox, just for the first setup.
- A **USB drive** with your games. FAT32, exFAT and NTFS all work.

Game Vault doesn't run in normal (Retail) mode. You can switch the Xbox back to Retail mode at any time, and Game Vault stays installed for when you come back.

## Step 1: Put the Xbox in Developer Mode

1. On the Xbox, get the free **Xbox Dev Mode** app from the Microsoft Store.
2. Follow its steps with your Partner Center account. The Xbox restarts into Developer Mode and opens **Dev Home**.

## Step 2: Turn on the Device Portal

1. In Dev Home, open **Remote Access Settings**.
2. Turn on **Xbox Device Portal** and set a user name and password. Write them down, you'll need them again.
3. Note the console's address. Dev Home shows it at the top left (something like `192.168.0.25`).
4. Make sure a profile is signed in on the Xbox.

## Step 3: Run the setup on your PC or Mac

**Windows**

1. Download **GameVault-Setup.zip** from the [latest release](https://github.com/skitzellez/xbox-game-vault/releases/latest) and unzip it.
2. Double-click **Install Game Vault (Windows)**. If Windows warns you, click **More info**, then **Run anyway**.

**Mac (beta, tested on macOS Sonoma 14.7)**

1. Download **GameVault-Setup-Mac-BETA.zip** from the [Mac setup beta](https://github.com/skitzellez/xbox-game-vault/releases/tag/mac-setup-beta-1).
2. Follow the step-by-step guide in [MAC-SETUP.md](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/MAC-SETUP.md).

## What the setup does

It walks you through these steps and tells you what it's doing at each one.

| Step | What happens |
|---|---|
| 1. The console | You type the console's address, Device Portal user name and password. |
| 2. What will be installed | It checks which apps are missing or out of date. |
| 3. Installing | Game Vault, xemu and the emulators go onto the Xbox. It also moves over anything you had in the older RetroArch or XBSX2 apps, and says what it moved. |
| 4. BIOS files | If you have BIOS files from your own consoles, type the folder or drive **on your PC** where they are (a drive letter like `E:` is enough). You can skip this. |
| 5. Controllers | Sets up controllers for the emulators. |
| 6. Games drives on this PC | If your games drive is plugged into the PC, it gets it ready for the Xbox. Nothing on it is erased. |
| 7. What to do on the console | A short list of what's left on the Xbox side. |
| 8. Keep this Xbox up to date | Optional. Your PC can install new releases by itself, checked every hour while the PC is on. |

The setup also turns on the Dev Home setting that makes new apps start as **Game** instead of **App**. That gives the emulators the full memory they need.

## Step 4: First start on the Xbox

1. In Dev Home, check that each new app says **Game** under **App type** (highlight it, press **Menu**, then **View details**). The setup sets this for you, so it should already say Game. If one says App, change it to Game. As an App, it gets too little memory to run games.
2. Start **Game Vault** and plug in your USB drive.
3. Game Vault asks if it may send problem reports. Saying yes really helps fixes happen. You can turn it off any time in [Options](Options).

That's it. Your games show up by themselves. Next: [Adding Games](Adding-Games).

## Installing by hand

If you'd rather install with the Device Portal yourself, or build from source, see [DEVELOPER.md](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/DEVELOPER.md).
