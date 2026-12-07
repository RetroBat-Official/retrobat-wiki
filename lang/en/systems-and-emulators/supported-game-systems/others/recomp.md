---
description: >-
  Native PC ports of console games: recompilations, decompilations and other
  community ports
---

# Recompilations

<div align="left"><figure><img src="../../../.gitbook/assets/recomp.png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

This page covers native PC ports of console games, such as recompilations and decompilations. No emulator is involved: RetroBat starts the port directly and waits for it to close.

RetroBat doesn't ship these ports. Install them with **Quiver Launcher** or **RecompLauncher**, or download them from their project pages, then supply the original game data as each port requires.

## At a glance

<table><thead><tr><th width="249"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\recomp</code></td></tr><tr><td><strong>Extensions</strong></td><td>.lnk .game .m3u .bat .decomp</td></tr><tr><td><strong>Default emulator</strong></td><td>quiverlauncher</td></tr><tr><td><strong>BIOS</strong></td><td>None (original game data required depending on the port)</td></tr><tr><td><strong>Controller configuration</strong></td><td>No, set it up in each port</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which launcher should I use?

<table><thead><tr><th width="162">Launcher</th><th width="341.75">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>quiverlauncher</strong> (default)</td><td>Large catalog of community ports (recompilations, decompilations), versions 3 and 4 supported, TV mode for controllers, cloud saves (Quiver 4).</td><td>Windows Defender may flag the Quiver zip (known false positive).</td></tr><tr><td><strong>recomplauncher</strong></td><td>Installs and updates the recompilations of its catalog from your games, Big Picture mode for controllers, automatic save backups.</td><td>Smaller catalog.</td></tr></tbody></table>

The emulator choice blocks nothing: whatever launcher is selected, RetroBat starts each game with the right launcher (a RecompLauncher game with RecompLauncher, a Quiver game with Quiver, any other port as is).

## Which game format?

<table><thead><tr><th width="127.75">Format</th><th>Content</th></tr></thead><tbody><tr><td><strong>.lnk</strong></td><td>Windows shortcut: created by the Quiver Launcher scan, or desktop shortcut of a port installed elsewhere (started as is, with its target, arguments and working folder).</td></tr><tr><td><strong>.m3u</strong></td><td>Text file with the executable path on the first line: full path, or relative to the <code>.m3u</code> folder (for example <code>..\..\emulators\recomplauncher\data\games\&#x3C;game>\&#x3C;game>.exe</code>). Created by the scan for RecompLauncher games and new Quiver 3 games.</td></tr><tr><td><strong>.game</strong></td><td>Text file with the executable path on the first line. The next lines are passed as arguments. A path starting with <code>.\</code> is relative to the file folder.</td></tr><tr><td><strong>.bat</strong></td><td>Batch file, run directly.</td></tr><tr><td><strong>.decomp</strong></td><td>Decomp port, see the <a href="recomp.md#decomp-ports-.decomp"><strong>Decomp ports (.decomp)</strong></a> section.</td></tr></tbody></table>

A `.m3u` you edited by hand is not rewritten by the scan.

If the game process doesn't have the same name as the executable, create a `.gameexe` file with the same name as the game, containing the process name.

## Controls

* RetroBat doesn't automatically configure controllers for these ports. Set up the controls in each port.
* **HOTKEY + START** closes the game and returns to RetroBat. In Quiver Launcher or RecompLauncher, it closes the launcher.

## Quiver Launcher

{% embed url="https://github.com/tgeorgiadis/quiver-launcher" %}

Quiver Launcher downloads, installs and updates community ports from GitHub and GitLab releases. RetroBat supports **Quiver 4** and the former **3.x** version (the version is detected automatically).

* **Opening:** select Quiver Launcher in the RetroBat menu (downloaded on first use), or enable **USER INTERFACE > RUN LAUNCHER** in the advanced options of the system or of a game. In fullscreen, Quiver 4 opens in **TV mode** (controller interface), unless you set this mode yourself in Quiver.

<div align="left"><figure><img src="../../../.gitbook/assets/image (478).png" alt=""><figcaption></figcaption></figure></div>

<div align="left"><figure><img src="../../../.gitbook/assets/image (479).png" alt=""><figcaption></figcaption></figure></div>

* **Adding games:**
  1. Install the games in Quiver Launcher and supply their data.
  2. Add them to RetroBat by enabling **MAIN MENU > GAME SETTINGS > SCAN RECOMPILATION (QUIVER / RECOMPLAUNCHER)**, or manually by moving a desktop shortcut into `roms\recomp`.
  3. Update the game list or restart RetroBat.
* **Original game data:** RetroBat adds to the Quiver 4 "Game copies" folders the `roms` folders that hold games (for example `roms\n64` for an N64 port). Quiver looks there first for the original game a port needs. Folders you added yourself are kept.
* **When a game starts:**
  * **Quiver 4**: RetroBat goes through Quiver (`QuiverLauncher.exe --launch`), which prepares and starts the game, cloud saves included. If Quiver refuses to start the game, RetroBat shows the reason given by Quiver.
  * **Quiver 3.x**: the game starts directly, follows the RetroBat fullscreen / windowed setting, and keeps its configuration and saves in `emulators\quiverlauncher\Apps\<game>`. If a game folder holds several executables, pick one first in Quiver Launcher, otherwise the scan skips it.
* For Perfect Dark, the **PERFECT DARK > REGION** option picks the Europe, USA or Japan executable.

{% hint style="warning" %}
Windows Defender may flag the Quiver Launcher zip as dangerous: this is a known false positive of the project.
{% endhint %}

## RecompLauncher

{% embed url="https://github.com/elripalda/RecompLauncher" %}

RecompLauncher installs and updates the recompilations of its catalog, from your own games.

* **Opening:** select RecompLauncher in the RetroBat menu, or choose the **RECOMPLAUNCHER** emulator and enable **USER INTERFACE > RUN LAUNCHER**. In fullscreen, it opens in **Big Picture** mode (controller interface).
* **First start:** no setup wizard. RetroBat creates the library and adds the `roms` folder to it, where RecompLauncher looks for the games you own.
* **Adding games:** install the games in RecompLauncher, then enable **SCAN RECOMPILATION (QUIVER / RECOMPLAUNCHER)**: RetroBat creates a `<game> (RecompLauncher).m3u` file in `roms\recomp` for each installed game.
* **When a game starts:** RetroBat starts it through RecompLauncher, without showing the library. If "Big Picture on startup" is enabled in RecompLauncher, the game also starts in Big Picture mode. Some games show their own menu first (N64 recompilations have no direct start; for Dusklight, see the "Skip Dusklight Main Menu" setting).
* **Saves:** games keep their saves where they put them (often in `%APPDATA%`). After each session, RecompLauncher keeps a zip copy in `emulators\recomplauncher\data\saves` (the last 10).
* RecompLauncher usage statistics are disabled.
* If you move the RetroBat folder, the library paths are updated on the next start.

## Ports installed elsewhere

A port installed elsewhere on your computer can also be added to `roms\recomp`, with a `.lnk` shortcut or a `.game`, `.m3u` or `.bat` file (see [**Which game format?**](recomp.md#which-game-format)). It is started as is.

### Decomp ports (.decomp)

A `.decomp` file placed in a console folder makes the port show up in that console's game list. It is always started as a decomp port, whatever emulator is selected. For example, a Star Fox 64 port can live in `roms\n64`.

Systems that accept `.decomp` files: MAME, CPS-III, Model 1, Model 2, Model 3, Naomi, Naomi 2, Saturn, Super Nintendo, Nintendo 64, GameCube, Wii, Wii U, Switch, Game Boy Advance, Nintendo DS, Nintendo 3DS, PlayStation, PlayStation 2, PlayStation 3, PlayStation 4, PSP, PS Vita, Xbox and Xbox 360, as well as `roms\recomp`.

{% hint style="warning" %}
RetroBat scans subfolders: files in the console format (for example `.zip` or `.wad`) inside a port folder also show up in the game list.
{% endhint %}

* **File content:** it can be empty; RetroBat then starts the first `.exe` next to it. To pick an executable, write on the first line:
  * its name, with or without `.exe` (only the `.decomp` folder is searched);
  * or its path, full or relative to the `.decomp` folder (for example `D:\Ports\Starship\Starship.exe`, `.\bin\Starship.exe` or `..\Ports\Starship\Starship`), with or without quotes, `.exe` optional. The port is then started from the executable folder, and the `.decomp` folder may hold no executable at all.
* A name or path that is not found falls back to the first executable of the `.decomp` folder.
* **Different process name:** create a `.gameexe` file with the same name, next to the `.decomp`, containing the process name. RetroBat waits about 6 seconds for it, then waits for it to close.

## Folders

| Content                                    | Folder                                                                |
| ------------------------------------------ | --------------------------------------------------------------------- |
| Games (shortcuts, `.m3u`…)                 | `roms\recomp`                                                         |
| Quiver 4: settings and library             | `emulators\quiverlauncher\data`                                       |
| Quiver 4: installed games                  | `emulators\quiverlauncher\data\apps` (or the folder chosen in Quiver) |
| Quiver 4: log (launch errors)              | `emulators\quiverlauncher\data\quiver.log`                            |
| Quiver 3.x: games, configuration and saves | `emulators\quiverlauncher\Apps\<game>`                                |
| RecompLauncher: installed games            | `emulators\recomplauncher\data\games`                                 |
| RecompLauncher: settings                   | `emulators\recomplauncher\data`                                       |
| RecompLauncher: save backups (zip)         | `emulators\recomplauncher\data\saves`                                 |

## Guides

### Moving from Quiver 3 to Quiver 4

On first start, Quiver 4 offers to import the version 3 library: nothing is moved without your consent. The old Quiver 3 `current` folder stays on the disk. Then run **SCAN RECOMPILATION**: existing shortcuts and `.m3u` files that still work are kept, the others are replaced with Quiver 4 shortcuts.

### Upgrading from N64RecompLauncher

Quiver Launcher replaces N64RecompLauncher. Copy `roms\n64recomp` to `roms\recomp`, then reinstall your games in Quiver Launcher: they aren't transferred.

To keep your saves, copy them from `emulators\n64recomplauncher\RecompiledGames\<game>` to `emulators\quiverlauncher\Apps\<game>`.

## Known issues

<table><thead><tr><th width="310.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>A Quiver 4 game doesn't start</td><td>RetroBat shows the reason given by Quiver (missing original game, incomplete install…). Details are in <code>emulators\quiverlauncher\data\quiver.log</code>. Open Quiver Launcher to fix the game install.</td></tr><tr><td>An installed game doesn't show up after the scan</td><td>Quiver 3.x: pick the game executable in Quiver Launcher if it has several. Then run <strong>SCAN RECOMPILATION</strong> again and update the game list.</td></tr><tr><td>Windows Defender blocks Quiver Launcher</td><td>Known false positive: allow the file in Windows Defender.</td></tr><tr><td>The game starts on its own menu</td><td>This is the game's menu (N64 recompilations, Dusklight…), not the launcher's.</td></tr></tbody></table>
