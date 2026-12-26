You don't need a USB drive for every game. Game Vault can play games from a shared folder on your PC, a NAS, or your own cloud.

## The easiest way: from your PC

1. Open Game Vault on the TV.
2. On the PC (Windows or Linux), run **Share Games With Xbox** from the setup folder and pick your games folder.
3. The TV asks if you want to add games from that PC. Press **A**.

That's it. Nothing to type. The PC gets its own account that can only read that folder, so your own Windows account and password are never used.

## A NAS or another shared folder

1. In Game Vault, press **LT** on the library screen, or open **Options > Library > Network games**.
2. Scan the code with your phone. The phone has to be on the same Wi-Fi or network as the Xbox.
3. Type the computer's name or IP address (like `192.168.0.10`), and its user name and password. For a NAS, use the NAS's own user name and password.
4. Pick the shared folder. Its games show up in the library.

The password stays on the Xbox, in the console's password vault. It never goes into a file, a log or a report.

## Your own cloud (Nextcloud and other WebDAV)

Nextcloud, ownCloud and other WebDAV clouds work too. On the phone page, paste a share link (like `https://cloud.example.com/s/AbC123`) or your WebDAV address in the first box.

- For a share link, leave the user name empty and type the link's password if it has one.
- For your own account, use an app password from Nextcloud's **Settings > Security**.

Games from a cloud download to the Xbox the first time you play them.

## How network games play

| Games | How they play |
|---|---|
| Original Xbox | Copied to the console the first time (straight from the network if you pick xemu) |
| Xbox 360 (ISO, Games on Demand, Arcade, unpacked games) | Straight from the network, no install or converting |
| PlayStation 3 | Straight from the network |
| PlayStation 2 (ISO) | Straight from the network |
| GameCube and Wii | Straight from the network |
| Wii U disc images (WUD/WUX) | Straight from the network |
| PlayStation and most cartridge consoles, zipped or not | Straight from the network |
| Everything else | Copied to the console the first time you play, then it starts right away |

Copied games stay on the console. When space runs low, the oldest ones go first, and they copy again the next time you play them.

## Turning a network place off

On the Network games screen, press **A** on a place to switch it off or on. Its password and settings are kept.

## It can't connect

Check that:

- the PC or NAS is on and on the same network as the Xbox
- Windows calls this network **Private**
- no VPN or antivirus firewall blocks file sharing
- the computer's name works. If not, use its IP address, that always works.

## Copy games from your PC to the USB drive

Want the games on the USB drive in the Xbox instead? Turn on **Options > Console > PC file access**. The TV shows an address you can type into File Explorer's address bar on your PC, or open in any web browser, with a user name and password.

New games show up in the library a few seconds after the last file arrives.

## Send games from your phone

**Options > Library > Send games from your phone.** Scan the code, pick game files on the phone, and keep the page open until every file says Done. They go to the USB drive in the Xbox.
