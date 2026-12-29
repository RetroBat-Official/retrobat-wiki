# TV Games

<div align="left"><figure><img src="../../../.gitbook/assets/image (918).png" alt="" width="431"><figcaption></figcaption></figure></div>

## Overview

**TV games** ("plug and play") are controllers or small boxes that hold their games and plug straight into the television. Mostly sold in the 2000s by Jakks Pacific, Radica, VTech, Atari, Namco, Senario… they offered arcade compilations, licensed games (Disney, Marvel, Star Wars…) or sports games with motion sensors.

RetroBat runs them with **MAME**, which emulates their chips (XaviX, SunPlus and others).

{% embed url="https://en.wikipedia.org/wiki/Handheld_TV_game" %}

## At a glance

<table><thead><tr><th width="222.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\tvgames</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="147.75">Emulator</th><th width="121.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>RetroArch menu, save states, netplay.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date: more devices supported.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.** If a device does not start, try **mame64**.

## BIOS

No BIOS is needed: each device is a full machine in MAME.

## Which game format?

<table><thead><tr><th width="154">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>MAME romset of the device.</td></tr></tbody></table>

The file name must be the MAME romset name. For a clone (another version of the same device), the parent romset must be in the same folder.

## Controls

RetroBat sets up the controllers automatically for every emulator. The buttons change from one device to another.

<table><thead><tr><th width="322.75">RetroBat controller</th><th>TV game</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad or joystick of the device</td></tr><tr><td>SOUTH, EAST, WEST, NORTH, L1, R1…</td><td>Action buttons</td></tr><tr><td>START, SELECT</td><td>Start, Select, Menu… buttons depending on the device</td></tr></tbody></table>

The MAME menu **Input (this machine)** lists the device buttons and where they are on the controller. With **mame64**, open it with **SELECT + SOUTH** or the **TAB** key.

Games with motion sensors (racket, bat, sword…) cannot be played, or play badly, with a controller.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="272.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>mame core: save states</td><td><code>saves\tvgames\libretro.mame</code></td></tr><tr><td>MAME: game saves</td><td><code>saves\mame\nvram</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>MAME: button configuration</td><td><code>saves\mame\cfg</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="301.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td>The romset does not match the MAME version, or it is a clone without its parent romset. Also try <strong>mame64</strong>.</td></tr><tr><td>A device starts but stays on a black screen or does not respond</td><td>Some devices are still badly emulated by MAME ("not working" status): nothing to set in RetroBat.</td></tr><tr><td>The game does not react to START</td><td>Check the MAME <strong>Input (this machine)</strong> menu: the start button is not the same on every device.</td></tr></tbody></table>
