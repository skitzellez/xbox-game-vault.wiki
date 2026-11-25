Most of this happens by itself. Your games, saves and settings are always kept.

## Game Vault updates itself

New versions of Game Vault download in the background and start the next time you open it. No PC or phone needed. If a new version ever has trouble starting, Game Vault goes back to the one before by itself.

The same goes for these emulators once you have a recent version:

- **xemu** (original Xbox)
- **Dolphin for Game Vault** (GameCube and Wii)
- **XBSX2 for Game Vault** (PlayStation 2)

Don't want anything to download on its own? Turn off **Options > Console > Automatic updates**. Updates still shows what's new, so you can update when it suits you.

## The orange RT badge

When something needs installing by hand, an orange **RT** badge shows next to the Game Vault logo. Press **RT** and follow the steps on the TV with your phone:

1. Scan the first QR code to download the update to your phone.
2. Scan the second one to open your Xbox's Device Portal. The phone has to be on the same Wi-Fi or network as the Xbox.
3. Sign in with your Device Portal user name and password from Dev Home.
4. Under **My games & apps**, tap **Add**, pick the downloaded file, then **Next** and **Start**.

When several updates are out, the emulators come first and Game Vault last. **RB** goes to the next one. You can also put them all on one QR code.

A few tips:

- If you played that emulator since the Xbox was turned on, quit it first (Xbox button, highlight it, **Menu**, **Quit**).
- If the phone warns that the connection isn't private, tap **Advanced** and carry on. It's your own Xbox.
- When the phone says it's done, press **B** and play. The Xbox finishes the update the next time that app starts (it may say queued until then).
- Installing an app for the first time? Open it once from Dev Home so Game Vault can see it. That's only needed the first time.

## With the PC setup

Running **GameVault-Setup.zip** from the [latest release](https://github.com/skitzellez/xbox-game-vault/releases/latest) again updates anything that's out of date. If you turned on step 8 during setup, your PC does this every hour by itself while the Xbox is on and no game is running.

To turn the PC auto-update off again, run `"Install Game Vault (Windows).bat" -RemoveAutoUpdate` from a Command Prompt in the setup folder.

## Do I have to update?

Usually not right away. A newer version shows a short notice once, and everything keeps working. Only when an old version has a serious problem does Game Vault ask you to update before you can start games.
