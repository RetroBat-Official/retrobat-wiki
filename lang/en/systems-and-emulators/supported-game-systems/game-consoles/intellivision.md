---
description: Mattel Electronics
---

# Intellivision

<div align="left"><figure><img src="../../../.gitbook/assets/image (800).png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **Intellivision** is **Mattel Electronics**' home console, released in 1979 in the United States. Its controllers, wired to the console, have a 16-direction disc, four side buttons and a 12-key keypad, on which game-specific overlays are slid. The **ECS** expansion (Entertainment Computer System) adds a keyboard and music, the **Intellivoice** adds speech synthesis. Mattel stopped the console in 1984, INTV Corporation sold it until 1990.

Its library has about 125 games: Astrosmash, Utopia, Night Stalker, B-17 Bomber, Burgertime, Lock'n'Chase, Advanced Dungeons & Dragons, Major League Baseball, Shark! Shark!, Thin Ice…

{% embed url="https://en.wikipedia.org/wiki/Intellivision" %}

## At a glance

<table><thead><tr><th width="232.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\intellivision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.int .bin .rom .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: freeintv</td></tr><tr><td><strong>BIOS</strong></td><td><code>exec.bin</code> and <code>grom.bin</code> (required)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro core, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro core, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro core</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="160">Emulator</th><th width="142.75">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: freeintv</strong> (default)</td><td>Everyone</td><td>Simple, on-screen mini-keypad, RetroAchievements, netplay.</td><td>No ECS, no Intellivoice.</td></tr><tr><td><strong>jzintv</strong></td><td>jzIntv users</td><td>Reference emulator: ECS, Intellivoice, recent homebrew games (extended GRAM), PAL mode.</td><td>No save states. Only the Exit hotkey is set up.</td></tr><tr><td><strong>bizhawk: IntelliHawk</strong></td><td>BizHawk users</td><td>RetroAchievements, save states in the RetroBat menu.</td><td>—</td></tr></tbody></table>

**If in doubt, keep libretro: freeintv.**

## BIOS

<table><thead><tr><th width="105.25">File</th><th width="88.25">Folder</th><th width="327">MD5</th><th>Used by</th></tr></thead><tbody><tr><td><code>exec.bin</code></td><td><code>bios</code></td><td>62e761035cb657903761800f4437b8af</td><td>All emulators (Executive ROM)</td></tr><tr><td><code>grom.bin</code></td><td><code>bios</code></td><td>0cd5946c6473e42e8e4c2137785e427f</td><td>All emulators (Graphics ROM)</td></tr><tr><td><code>ecs.bin</code></td><td><code>bios</code></td><td>—</td><td>jzIntv, with <strong>ENABLE ECS</strong> (optional)</td></tr></tbody></table>

Files must have exactly these names.

## Which game format?

<table><thead><tr><th width="165.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.int</strong>, <strong>.rom</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.bin</strong></td><td>Cartridge image. With jzIntv, a <code>.cfg</code> file with the same name can come with it (cartridge memory map): keep them together.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed game (one game per archive, with its <code>.cfg</code> if any).</td></tr></tbody></table>

## Controls

RetroBat sets up controllers automatically for all emulators, for two players.

<table><thead><tr><th width="225.25">RetroBat controller</th><th>libretro: freeintv</th></tr></thead><tbody><tr><td>D-pad</td><td>Disc (8 directions)</td></tr><tr><td>Left stick</td><td>Disc (16 directions)</td></tr><tr><td>Right stick</td><td>Keypad (keys 1 to 9)</td></tr><tr><td>EAST</td><td>Left action button</td></tr><tr><td>SOUTH</td><td>Right action button</td></tr><tr><td>WEST</td><td>Top action button</td></tr><tr><td>NORTH</td><td>Last keypad key used (e.g. hyperspace in Astrosmash)</td></tr><tr><td>L1 / R1</td><td>On-screen mini-keypad</td></tr><tr><td>L2</td><td>Keypad: Clear</td></tr><tr><td>R2</td><td>Keypad: Enter</td></tr><tr><td>L3</td><td>Keypad: 0</td></tr><tr><td>R3</td><td>Keypad: 5</td></tr><tr><td>START</td><td>Pause</td></tr><tr><td>SELECT</td><td>Swap the left and right controllers</td></tr></tbody></table>

Some games read the left controller, others the right one: with a single controller, SELECT (freeintv), **CONTROLS > SWAP CONTROLLERS** (BizHawk) or **CONTROLS > USE RIGHT PAD FOR PLAYER 1** (jzIntv) switch from one to the other.



With jzIntv, the **CONTROLLER MAPPING** menu chooses the action of each button, and **CONTROLS > USE OWN KBHACK FILE** loads your own key file.

### Hotkeys

freeintv uses the standard RetroArch hotkeys. BizHawk uses the common RetroBat hotkeys. With jzIntv, only HOTKEY + START (exit) is set up. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="239">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\intellivision</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>freeintv: save states</td><td><code>saves\intellivision\libretro.freeintv</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\intellivision\bizhawk\sstates\IntelliHawk</code></td></tr><tr><td>BizHawk: screenshots</td><td><code>screenshots\bizhawk\intellivision</code></td></tr><tr><td>jzIntv: per-game options</td><td><p><code>roms\intellivision\&#x3C;game>.commands</code></p><p><code>roms\intellivision\default.commands</code></p></td></tr></tbody></table>

## Guides

### jzIntv per-game options (.commands file)

A `<game name>.commands` text file next to the game (or `default.commands` for all games) gives jzIntv its own arguments, one or more per line (for example `-s1` for the ECS or `-v1` for the Intellivoice). It replaces the RetroBat **ECS**, **PAL**, **SCREEN RESOLUTION** and **GRAM SIZE** options. Arguments are those of the jzIntv documentation.

### Other useful options

<table><thead><tr><th width="142">Emulator</th><th width="309.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td>jzIntv</td><td><strong>EMULATION > ENABLE ECS</strong></td><td>ECS expansion (needs <code>ecs.bin</code>).</td></tr><tr><td>jzIntv</td><td><strong>EMULATION > FORCE PAL</strong></td><td>European games at 50 Hz.</td></tr><tr><td>jzIntv</td><td><strong>EMULATION > GRAM SIZE</strong></td><td>Extended graphics memory of some homebrew games.</td></tr><tr><td>BizHawk</td><td><strong>CONTROLS > CONTROLLER TYPE</strong></td><td>Analog disc or standard controller.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="336.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start or "grom.bin or exec.bin not found in bios folder!"</td><td><code>exec.bin</code> or <code>grom.bin</code> is missing from <code>bios</code>, or it does not have exactly this name.</td></tr><tr><td>The controller does not respond</td><td>The game reads the other controller: press SELECT (freeintv) or see <a href="intellivision.md#controls"><strong>Controls</strong></a>.</td></tr><tr><td>A <code>.bin</code> game crashes or displays badly with jzIntv</td><td>The game <code>.cfg</code> file is missing: it must be next to the <code>.bin</code>, with the same name.</td></tr><tr><td>An ECS or Intellivoice game does not work</td><td>Use jzIntv with <strong>ENABLE ECS</strong> (and <code>ecs.bin</code>), or a <code>.commands</code> file.</td></tr></tbody></table>
