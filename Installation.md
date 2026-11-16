# Installation

## What you need

- An **Xbox Series X** (recommended) or **Series S**. Xbox One consoles are not recommended.
- **Developer Mode** on the console. It needs a Microsoft Partner Center developer account, which has a one-time fee. Microsoft's guide: [Xbox Developer Mode activation](https://learn.microsoft.com/windows/uwp/xbox-apps/devkit-activation).
- A **Windows PC** (or a Mac, beta) on the same network, only for the first setup.
- A **USB drive** with your games.

## Step by step

1. **Turn on Developer Mode.** Get the free **Xbox Dev Mode** app from the Microsoft Store on the Xbox and follow its steps. You can switch back to normal (Retail) mode any time.
2. **Turn on the Device Portal.** On the console, open **Dev Home** > **Remote Access Settings**, turn on the Device Portal and pick a user name and password. Make sure a profile is signed in.
3. **Download the setup.** Get **GameVault-Setup.zip** from the [latest release](https://github.com/skitzellez/xbox-game-vault/releases/latest) and unzip it.
   - **Windows:** double-click **Install Game Vault.bat**. If Windows asks, click **More info** > **Run anyway**.
   - **Mac (beta):** follow the [Mac setup guide](https://github.com/skitzellez/xbox-game-vault/blob/main/docs/MAC-SETUP.md).
4. **Type in the console's address, user name and password.** The setup installs Game Vault and all the emulators. Anything you had in the older RetroArch or XBSX2 apps is moved over.
5. **Set App type to Game.** In **Dev Home**, highlight each new app, press **Menu** > **View details**, and set **App type** to **Game**.
   > ⚠️ This matters. As an *App*, the Xbox gives it too little memory to emulate anything.
6. **Start Game Vault** and plug in your USB drive. Done.

## Next

- Put your games on the drive: [[Adding Games]]
- Later updates: [[Updating]] (press **RT** in Game Vault)
