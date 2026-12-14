# EasyRPG

<div align="left"><figure><img src="../../../.gitbook/assets/image (902).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

**RPG Maker 2000** and **RPG Maker 2003** (ASCII and Enterbrain) are tools for making Japanese-style role-playing games. Thousands of fan games were made with them, including **Yume Nikki** and **Ib**.

**EasyRPG Player** is a free engine that runs these games without RPG Maker. In RetroBat, it is used as a libretro core.

{% embed url="https://easyrpg.org/" %}

## At a glance

<table><thead><tr><th width="244"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\easyrpg</code></td></tr><tr><td><strong>Extensions</strong></td><td>.easyrpg .lbd .7z .zip .rar .squashfs</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: easyrpg</td></tr><tr><td><strong>BIOS</strong></td><td>None (RTP for some games, see BIOS)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="161.5">Emulator</th><th width="105.5">For whom?</th><th width="300">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: easyrpg</strong> (default)</td><td>Everyone</td><td>RPG Maker 2000 and 2003 games, in-game saves, fast forward.</td><td>No save states.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

Some games do not include the standard RPG Maker graphics and sounds: they need the **RTP** (Run Time Package) of the version used to make them. Without it, the game shows missing pictures or sounds, or an error message.

<table><thead><tr><th width="156.5">Folder</th><th>Content</th></tr></thead><tbody><tr><td><code>bios\rtp\2000</code></td><td>RPG Maker 2000 RTP (unpacked files: <code>Backdrop</code>, <code>Battle</code>, <code>CharSet</code>… folders)</td></tr><tr><td><code>bios\rtp\2003</code></td><td>RPG Maker 2003 RTP</td></tr></tbody></table>

The RTPs can be downloaded from the EasyRPG website, **RTP** section. Many games come complete and do not need one.

## Which game format?

An RPG Maker game is a **folder** that holds `RPG_RT.ldb`, `RPG_RT.lmt`, `Map*.lmu` files and subfolders (`CharSet`, `Music`…).

<table><thead><tr><th width="181.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.easyrpg</strong></td><td>The game folder, renamed with the <code>.easyrpg</code> extension (see Guides).</td></tr><tr><td><strong>.zip</strong></td><td>The game folder compressed as zip.</td></tr></tbody></table>

Games in `.7z`, `.rar` and `.squashfs` do not start with this core: unpack them, then rename the folder to `.easyrpg`.

## Controls

RetroBat sets up controllers automatically.

<table><thead><tr><th width="257.75">RetroBat controller</th><th>EasyRPG</th></tr></thead><tbody><tr><td>D-pad / left stick</td><td>Move</td></tr><tr><td>EAST</td><td>Confirm, talk</td></tr><tr><td>SOUTH</td><td>Cancel, open the menu</td></tr><tr><td>NORTH</td><td>Cancel, open the menu</td></tr><tr><td>WEST</td><td>Shift</td></tr><tr><td>START</td><td>EasyRPG settings</td></tr><tr><td>SELECT</td><td>Reset the game (back to the title screen)</td></tr><tr><td>R2</td><td>Fast forward</td></tr><tr><td>Right stick</td><td>Number pad keys 1 to 9</td></tr><tr><td>L3 / R3</td><td>Number pad keys 0 / 5</td></tr><tr><td>L1, R1, L2</td><td>Test functions (only when the game is in test mode)</td></tr></tbody></table>

Beware: **SELECT** alone resets the game without asking for confirmation. Save before touching it.

The settings menu (**START**) sets EasyRPG's picture, sound and keys.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="290.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>EasyRPG settings</td><td><code>bios\easyrpg-player\config.ini</code></td></tr><tr><td>RTP</td><td><code>bios\rtp\2000</code>, <code>bios\rtp\2003</code></td></tr><tr><td>In-game saves (<code>Save01.lsd</code>…)</td><td>In the game folder; for a <code>.zip</code> game, in a folder created next to the archive</td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Adding a game

1. Copy the game folder into `roms\easyrpg`.
2. Rename the folder by adding `.easyrpg` to the end of its name: `Yume Nikki` becomes `Yume Nikki.easyrpg`.
3. Update the game list.

EmulationStation shows the folder as a single game.

<div align="left"><figure><img src="../../../.gitbook/assets/image (903).png" alt=""><figcaption></figcaption></figure></div>

## Known issues

| Problem                                              | Solution                                                                               |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Missing pictures or sounds, message about the RTP    | Install the RTP of the right version in `bios\rtp\2000` or `bios\rtp\2003` (see BIOS). |
| The `.7z`, `.rar` or `.squashfs` game does not start | Unpack it and rename the folder to `.easyrpg`, or compress it as `.zip`.               |
| The game went back to the title screen               | **SELECT** resets the game.                                                            |
