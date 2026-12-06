---
description: RealRTCW
---

# Return To Castle Wolfenstein

<div align="left"><figure><img src="../../../.gitbook/assets/image (831).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

**Return to Castle Wolfenstein** (Gray Matter / id Software, 2001) is a first-person shooter on the Quake III engine.

RetroBat uses **RealRTCW**, an improved version of the game: widescreen, high resolution, new options and fixes.

The game files are not provided: use the ones from your own copy (Steam, GOG, CD).

{% embed url="https://github.com/wolfetplayer/RealRTCW" %}

## At a glance

<table><thead><tr><th width="247.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\rtcw</code></td></tr><tr><td><strong>Extensions</strong></td><td>.rtcw</td></tr><tr><td><strong>Default emulator</strong></td><td>rtcw (RealRTCW)</td></tr><tr><td><strong>BIOS</strong></td><td>None (game and engine files to provide)</td></tr><tr><td><strong>Controller setup</strong></td><td>No: keyboard and mouse</td></tr><tr><td><strong>Save states</strong></td><td>No: in-game saves</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr><tr><td><strong>Light guns</strong></td><td>—</td></tr><tr><td><strong>Wheels</strong></td><td>—</td></tr><tr><td><strong>Optional BIOS</strong></td><td>—</td></tr></tbody></table>

## BIOS

No BIOS is needed. You need:

* the files of your game: `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3`, `sp_pak3.pk3`, `sp_pak4.pk3`;
* the RealRTCW engine files (pack below), including `z_zrealrtcw_ui.pk3`.

All of them go to `roms\rtcw\Main`. RetroBat checks these files and shows the missing file.

## Which game format?

A `.rtcw` file placed in the game folder (`roms\rtcw\Main` for the base game) starts this game. The file can be empty; each written line is added to the command line (for example `+set g_gametype 0`).

A mod goes in its own folder of `roms\rtcw`, with its `.rtcw` file: RetroBat starts the mod of this folder.

## Controls

The game is played with keyboard and mouse. RetroBat does not configure a controller.

### Hotkeys

<table><thead><tr><th width="246.5">Hotkey</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quit</td></tr></tbody></table>

## Folders

<table><thead><tr><th width="239">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Base game</td><td><code>roms\rtcw\Main</code></td></tr><tr><td>Mods</td><td><code>roms\rtcw\&#x3C;mod></code></td></tr><tr><td>Saves</td><td><code>roms\rtcw\&#x3C;game folder>\save</code> (copied to <code>saves\rtcw\&#x3C;game folder></code>)</td></tr><tr><td>Configuration</td><td><code>roms\rtcw\&#x3C;game folder>\realrtcwconfig.cfg</code></td></tr></tbody></table>

## Guides

### Install the game

1. Copy `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3`, `sp_pak3.pk3` and `sp_pak4.pk3` from your game (`Main` folder) to `roms\rtcw\Main`.
2. Create a text file named `rtcw`, change its extension to `.rtcw` and put it in `roms\rtcw\Main`.
3. Download the engine files pack:

{% embed url="https://www.retrobat.org/repo/downloads/rtcw_pack.7z" %}

{% hint style="info" %}
This pack can also be downloaded from the RetroBat **Content downloader**.
{% endhint %}

4. Extract it to `roms\rtcw\Main`.

The `roms\rtcw\Main` folder then contains:

<div align="left"><figure><img src="../../../.gitbook/assets/image (832).png" alt=""><figcaption></figcaption></figure></div>

### Options

* **SCREEN RESOLUTION** on AUTOMATIC(NATIVE) uses the screen resolution; **GAME ASPECT RATIO** switches to widescreen.
* **USER INTERFACE > ENABLE SUBTITLES** shows the dialogs.

## Known issues

<table><thead><tr><th width="312.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>"RealRTCW engine files not found in roms/rtcw/Main folder."</td><td>Extract the engine pack to <code>roms\rtcw\Main</code>.</td></tr><tr><td>"Missing file: …"</td><td>Copy the <code>.pk3</code> file shown from your game.</td></tr></tbody></table>
