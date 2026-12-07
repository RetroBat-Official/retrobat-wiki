---
description: Magnavox
---

# Odyssey²

<div align="left"><figure><img src="../../../.gitbook/assets/image (852).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Overview

The **Odyssey²** (Magnavox, 1978), sold in Europe as the **Videopac G7000** (Philips), is one of the first cartridge consoles. It stands out with its **built-in keyboard**, used by educational games and to choose the game mode. It was followed in 1983 by the **Videopac+ G7400**, with improved graphics.

Notable games include K.C. Munchkin!, Quest for the Rings, Pick Axe Pete!, Killer Bees! and Attack of the Timelord!

{% embed url="https://en.wikipedia.org/wiki/Magnavox_Odyssey_2" %}

## At a glance

<table><thead><tr><th width="225.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\odyssey2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: o2em</td></tr><tr><td><strong>BIOS</strong></td><td><code>o2rom.bin</code> (o2em), MAME romsets (MAME)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic (o2em, BizHawk)</td></tr><tr><td><strong>Save states</strong></td><td>libretro: o2em, libretro: mame, BizHawk; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: o2em, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?     | Strengths                                                                   | Limitations                              |
| ---------------------------- | ------------- | --------------------------------------------------------------------------- | ---------------------------------------- |
| **libretro: o2em** (default) | Everyone      | Simple, virtual keyboard, keys 0 to 6 on the controller, RetroAchievements. | —                                        |
| **libretro: mame**           | MAME users    | Every model (Videopac+, Jopac, Odyssey 3), voice cartridge, netplay.        | MAME BIOS. Console keys on the keyboard. |
| **mame64** (MAME)            | MAME users    | Same models as the mame core, with standalone MAME.                         | Save states with hotkeys.                |
| **bizhawk: O2Hawk**          | BizHawk users | RetroAchievements, save states in the RetroBat menu, G7400 mode.            | —                                        |

**When in doubt, keep libretro: o2em.**

## BIOS

<table><thead><tr><th width="114.5">File</th><th width="75.25">Folder</th><th width="331.5">MD5</th><th>Used by</th></tr></thead><tbody><tr><td><code>o2rom.bin</code></td><td><code>bios</code></td><td>562d5ebf9e030a40d6fabfc2f33139fd</td><td>o2em, BizHawk: Odyssey² / Videopac G7000 (required)</td></tr><tr><td><code>c52.bin</code></td><td><code>bios</code></td><td>f1071cdb0b6b10dde94d3bc8a6146387</td><td>o2em, BizHawk: Videopac C52 (France)</td></tr><tr><td><code>g7400.bin</code></td><td><code>bios</code></td><td>c500ff71236068e0dc0d0603d265ae76</td><td>o2em, BizHawk: Videopac+ G7400</td></tr><tr><td><code>jopac.bin</code></td><td><code>bios</code></td><td>279008e4a0db2dc5f1c048853b033828</td><td>o2em: Jopac JO7400 (France)</td></tr></tbody></table>

With MAME, put the romset of the emulated model in `bios` (`videopac.zip` by default, `videopacp.zip`, `videopacf.zip`, `odyssey2.zip`, `odyssey3.zip`, `jopac.zip`) with its dependencies (`i8244.zip`, `i8245.zip`, `ef9340_1.zip`), and `voice.zip` for the voice cartridge.

## Which game format?

<table><thead><tr><th width="174">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or MAME romset (<code>videopac</code> software list).</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically for o2em and BizHawk. Many games ask for a keyboard key at start (game choice or number of players): with o2em, keys 0 to 6 are on the controller, the others on the virtual keyboard.

| RetroBat controller | libretro: o2em   | BizHawk  |
| ------------------- | ---------------- | -------- |
| D-pad               | Joystick         | Joystick |
| SOUTH               | Action           | Action   |
| NORTH               | 0                | —        |
| L1 / R1             | 1 / 2            | —        |
| L2 / R2             | 3 / 4            | —        |
| L3 / R3             | 5 / 6            | —        |
| SELECT              | Virtual keyboard | —        |

The PC keyboard works as the console keyboard with every emulator. With BizHawk and MAME, the console keys are not on the controller: use the keyboard or a [**PadToKey**](../../../controllers/pad2key.md) profile.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME and BizHawk use the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="265.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\odyssey2</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>libretro cores: save states</td><td><code>saves\odyssey2\libretro.&#x3C;core></code> (e.g. <code>saves\odyssey2\libretro.o2em</code>)</td></tr><tr><td>BizHawk: save states</td><td><code>saves\odyssey2\bizhawk\sstates\O2Hawk</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Other useful options

<table><thead><tr><th width="108.25">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>o2em</td><td><strong>EMULATION > FORCE HARDWARE</strong></td><td>Odyssey² (default), Videopac C52, Videopac+ G7400 or Jopac. Needs the matching BIOS.</td></tr><tr><td>o2em</td><td><strong>CONTROLS > SWAP GAMEPADS</strong></td><td>For the games that read the port 2 controller.</td></tr><tr><td>o2em</td><td><strong>VISUAL RENDERING > CRT GHOSTING EFFECT</strong></td><td>Needed by some visual effects (flickering).</td></tr><tr><td>BizHawk</td><td><strong>EMULATION > EMULATE G7400</strong></td><td>Starts the console as a Videopac+ G7400.</td></tr><tr><td>MAME</td><td><strong>EMULATION > MODEL TO EMULATE</strong></td><td>Model choice (Videopac G7000 by default).</td></tr><tr><td>MAME</td><td><strong>EMULATION > USE VOICE CARTRIDGE</strong></td><td>The Voice cartridge, for talking games (needs <code>voice.zip</code>).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="335.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start, black screen</td><td><code>o2rom.bin</code> is missing in <code>bios</code> (o2em, BizHawk), or the MAME romset of the model is missing (MAME).</td></tr><tr><td>The game stays on a "SELECT GAME" screen</td><td>Press a keyboard key (1, 2…): L1 / R1 with o2em, or the keyboard.</td></tr><tr><td>The joystick does not respond</td><td>The game reads the port 2 controller: enable <strong>SWAP GAMEPADS</strong> (o2em).</td></tr><tr><td>A Videopac+ game looks wrong</td><td>Choose the Videopac+ G7400 (<strong>FORCE HARDWARE</strong>, <strong>EMULATE G7400</strong> or <strong>MODEL TO EMULATE</strong>).</td></tr></tbody></table>
