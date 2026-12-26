Some systems need a BIOS file to start games. Game Vault never ships copyrighted BIOS files. Where a free, open-source one exists, it comes built in, so many systems work with nothing extra.

## Where to put them

Put BIOS files from your own consoles in the **`Game Vault\bios`** folder on your USB drive. Game Vault also finds them in any `bios` or `RetroArch\system` folder on the drive.

You can also hand them to the PC setup (step 4). Type the folder or drive on your PC where they are, and the setup copies them over.

To see what each system has, open **Options > Systems > BIOS**.

## What each system needs

| System | Needs | Without your own |
|---|---|---|
| Original Xbox | Your own Xbox BIOS and MCPX 1.0 boot ROM (512 bytes) for online play and the Xbox dashboard | A free BIOS (OXOS) is built in. Games play offline. |
| PlayStation | Your own PS1 BIOS plays the most games | A free BIOS (OpenBIOS) is built in |
| PlayStation 2 | A BIOS from a PS2 you own (4 MB, often named `SCPH-....bin`) plays the most games | A free BIOS (OpenPS2BIOS, beta) is built in. Many games play, not all. |
| Sega Saturn | Your own Saturn BIOS for Game Vault · Ymir | Plays in RetroArch with its built-in replacement |
| Sega CD | Your own Sega CD BIOS | Needed |
| PC Engine CD / TurboGrafx-CD | The CD system card from a console you own | Needed. Game Vault sets it up once it's in the folder. |
| Arcade (Neo Geo and others) | BIOS sets like `neogeo.zip`, kept in the same folder as the games | Needed for those boards |
| NAOMI and Atomiswave | `naomi.zip`, `awbios.zip` and so on, next to the game or in Flycast's data folder | Needed |
| Atari ST | Your own TOS ROM (`tos.img`) | A free one (EmuTOS) is built in |
| MSX | Your own MSX BIOS | A free one (C-BIOS) is built in |
| Sharp X68000 | Your own X68000 BIOS | A free one is built in |
| The newest systems | Many need their own files. Each system's page on [gamevault.fyi](https://gamevault.fyi/#systems) names them. | Needed for most of them |

When your own BIOS is there, Game Vault uses it first. In **Options > Systems > BIOS** you can switch a system to **Free** or back to **Automatic**.

## Original Xbox setup

The first time you start an original Xbox game, Game Vault looks on your USB drive for your own Xbox BIOS and boot ROM. If it finds them, it sets them up. If not, the game just starts with the free BIOS.

Added your own files later? Open **Options > Systems > Xbox setup** to run it again.

## A BIOS doesn't show up

- Check that it's in `Game Vault\bios` on the drive that's plugged into the Xbox.
- Check that it's a real dump from your own console, not a renamed or broken file. For the Xbox, the boot ROM has to be the 1.0 version.
- Open **Options > Systems > BIOS** to see what Game Vault found.
