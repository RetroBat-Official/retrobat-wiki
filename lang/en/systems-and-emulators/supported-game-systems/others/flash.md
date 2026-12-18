---
description: Adobe
---

# Flash

<div align="left"><figure><img src="../../../.gitbook/assets/image (907).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

**Flash** (Macromedia, then Adobe) was used for more than twenty years to make animations and games for web browsers. Thousands of Flash games were published on sites such as Newgrounds or Kongregate. Adobe ended Flash Player at the end of 2020: these games, `.swf` files, no longer run in browsers.

RetroBat runs them with two programs: **ArcadeFlashWeb**, which plays Flash games without installing Flash Player, and **Ruffle**, a free Flash emulator.

{% embed url="https://en.wikipedia.org/wiki/Adobe_Flash" %}

{% embed url="https://ruffle.rs/" %}

## At a glance

<table><thead><tr><th width="289"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\flash</code></td></tr><tr><td><strong>Extensions</strong></td><td>.swf</td></tr><tr><td><strong>Default emulator</strong></td><td>arcadeflashweb</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>No (keyboard and mouse; controller with pad2key)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?                                       | Strengths                                                                                                 | Limitations                                         |
| ---------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| **arcadeflashweb** (default) | Everyone                                        | Runs most Flash games, old and recent. Saves and screenshots in the RetroBat folders.                     | Made for Windows 7 to 10.                           |
| **ruffle**                   | Older games, or if arcadeflashweb does not work | Free and up-to-date emulator. Very good with older games (ActionScript 1 and 2). Picture quality options. | Some recent games (ActionScript 3) do not work yet. |

**If in doubt, keep arcadeflashweb**, and try **ruffle** for a game that does not work.

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="276.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.swf</strong></td><td>The Flash game.</td></tr></tbody></table>

Most games fit in a single `.swf` file. A game that loads other files, or that needs a connection to its original site (online scores, mandatory ads), may not start.

## Controls

Flash games are played with the keyboard and mouse. To play with a controller, use [pad2key](../../../controllers/pad2key.md): it turns controller buttons into keyboard keys, configurable for the system or for each game.

### Hotkeys

<table><thead><tr><th width="262.75">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Quit the game</td><td>HOTKEY + START</td></tr></tbody></table>

## Useful options

In the advanced system or game settings:

* **VIDEO > VIDEO MODE**, **FORCE FULLSCREEN**: both emulators.
* **VIDEO > MONITOR INDEX**: screen used (ruffle).
* **VISUAL RENDERING > VIDEO QUALITY** (ruffle): from LOW to 16x AA; HIGH by default.
* **DRIVERS > VIDEO** (ruffle): VULKAN or DIRECTX 12, to try in case of a black screen.
* **USER INTERFACE > SHOW EMULATOR GUI** (ruffle): maximized window with the Ruffle menu, instead of fullscreen.

## Folders

<table><thead><tr><th width="309">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Saves (arcadeflashweb)</td><td><code>saves\flash</code></td></tr><tr><td>Saves (ruffle)</td><td><code>%LOCALAPPDATA%\ruffle\SharedObjects</code></td></tr><tr><td>Screenshots (arcadeflashweb)</td><td><code>screenshots</code></td></tr></tbody></table>

To open `%LOCALAPPDATA%`, type it in the address bar of Windows File Explorer.

## Known issues

| Problem                                        | Solution                                                                                |
| ---------------------------------------------- | --------------------------------------------------------------------------------------- |
| White or black screen, the game does not start | Try the other emulator. With ruffle, also change **DRIVERS > VIDEO**.                   |
| The game waits for a click to start            | Normal for many Flash games: click in the picture with the mouse.                       |
| The controller does nothing                    | Flash games do not read the controller: use [pad2key](../../../controllers/pad2key.md). |
| Progress is lost when switching emulator       | Each emulator keeps its own saves (see [Folders](flash.md#folders)).                    |
