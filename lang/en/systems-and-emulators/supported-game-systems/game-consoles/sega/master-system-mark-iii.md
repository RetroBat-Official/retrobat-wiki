---
description: Sega
---

# Master System - Mark III

| <p></p><p><img src="../../../../.gitbook/assets/image (802).png" alt="" data-size="original"></p> | <p></p><p><img src="../../../../.gitbook/assets/image (803).png" alt="" data-size="original"></p> |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |

## Overview

The **Mark III** is Sega's third 8-bit home console, released in Japan in October 1985. It was sold in the West as the **Master System** (1986 in North America, 1987 in Europe), then as the **Master System II** (1990). Overshadowed by the NES in Japan and the United States, it was a big success in Europe and Brazil.

Its library includes Alex Kidd in Miracle World, Phantasy Star, Wonder Boy III: The Dragon's Trap, Sonic the Hedgehog, Castle of Illusion, Shinobi, R-Type, Golvellius… Several accessories are emulated in RetroBat: the **Light Phaser** gun, the **SegaScope 3-D** glasses, the Japanese **FM chip**, the paddle and the Sports Pad.

The console also plays SG-1000 games: they go in `roms\sg1000`. Game Gear games go in `roms\gamegear`.

{% embed url="https://en.wikipedia.org/wiki/Master_System" %}

## At a glance

<table><thead><tr><th width="236.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\mastersystem</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .sms .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: genesis_plus_gx</td></tr><tr><td><strong>BIOS</strong></td><td>None (optional)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, BizHawk, jgenesis, BlastEm; Mesen, Mednafen and ares with hotkeys; Kega Fusion from its menu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro cores, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                                  | For whom?         | Strengths                                                                                                        | Limits                                             |
| ----------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **libretro: genesis\_plus\_gx** (default) | Everyone          | Very accurate, Light Phaser, paddle, Sports Pad, Master Tap, Graphic Board, FM chip, RetroAchievements, netplay. | No 3D glasses setting.                             |
| **libretro: picodrive**                   | Low-end PCs       | Fast, Korean games (adjustable mapping), FM chip.                                                                | No gun.                                            |
| **libretro: gearsystem**                  | Everyone          | Accurate, Light Phaser, paddle, Sports Pad, 3D glasses setting, FM chip.                                         | —                                                  |
| **libretro: fbneo**                       | FBNeo users       | Games in the FBNeo format.                                                                                       | Games must follow the FBNeo romset names.          |
| **jgenesis**                              | Curious players   | Recent and accurate multi-system emulator, FM chip.                                                              | No gun. No RetroAchievements.                      |
| **blastem**                               | BlastEm users     | Accurate Mega Drive emulator, with a Master System mode.                                                         | No gun. No RetroAchievements.                      |
| **mednafen**                              | Mednafen users    | Solid emulation, FM chip.                                                                                        | No RetroAchievements. Save states with hotkeys.    |
| **mesen**                                 | Mesen users       | Mesen 2: accurate emulation, Light Phaser, FM chip, debugging tools.                                             | No RetroAchievements. Save states with hotkeys.    |
| **ares**                                  | Purists           | Very accurate emulation.                                                                                         | No RetroAchievements. Save states with hotkeys.    |
| **kega-fusion**                           | Nostalgic players | Kega Fusion, a historic Sega emulator.                                                                           | No longer updated. Only the Exit hotkey is set up. |
| **bizhawk: SMSHawk**                      | BizHawk users     | Light Phaser, FM chip, RetroAchievements, save states in the RetroBat menu.                                      | —                                                  |

**If in doubt, keep libretro: genesis\_plus\_gx.**

## BIOS

The Master System does not need a BIOS: all emulators start games without it. The original BIOS shows the Sega logo at startup.

<table><thead><tr><th>File</th><th width="196.75">Description</th><th width="86.5">Folder</th><th>md5</th></tr></thead><tbody><tr><td><code>[BIOS] Sega Master System (USA, Europe) (v1.3).sms</code></td><td>Europe / USA BIOS (ares, BizHawk)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr><tr><td><code>[BIOS] Sega Master System (Japan) (v2.1).sms</code></td><td>Japanese BIOS (ares, BizHawk)</td><td><code>bios</code></td><td>24a519c53f67b00640d0048ef7089105</td></tr><tr><td><code>bios_E.sms</code></td><td>Europe BIOS (genesis_plus_gx)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr><tr><td><code>bios_U.sms</code></td><td>USA BIOS (genesis_plus_gx)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr><tr><td><code>bios_J.sms</code></td><td>Japanese BIOS (genesis_plus_gx)</td><td><code>bios</code></td><td>24a519c53f67b00640d0048ef7089105</td></tr><tr><td><code>bios.sms</code></td><td>BIOS (gearsystem)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr></tbody></table>

These files are optional and checked by RetroBat. They are the same BIOS under several names: copy the ones used by your emulator. To boot on the BIOS:

<table><thead><tr><th width="237.75">Emulator</th><th>Option</th></tr></thead><tbody><tr><td>genesis_plus_gx core</td><td><strong>EMULATION > START ORIGINAL BIOS</strong></td></tr><tr><td>gearsystem core</td><td><strong>EMULATION > ENABLE BIOS</strong></td></tr><tr><td>BizHawk</td><td><strong>EMULATION > USE SMS BIOS</strong></td></tr><tr><td>ares</td><td>Automatic when the file is present</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="164">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.sms</strong></td><td>Image of a cartridge or a Sega Card.</td></tr><tr><td><strong>.bin</strong></td><td>Same content as a <code>.sms</code>, with another extension.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game (one game per archive). With fbneo: romset in the FBNeo format.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically for all emulators. The Master System controller has two buttons, **1** and **2**. The **PAUSE** button is on the console: it is mapped to START.

<table><thead><tr><th width="216.5">RetroBat controller</th><th>Master System</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>1</td></tr><tr><td>EAST</td><td>2</td></tr><tr><td>START</td><td>PAUSE (console button)</td></tr></tbody></table>

<div align="left"><figure><img src="https://github.com/RetroBat-Official/retrobat-tattoos/blob/main/default/mastersystem.png?raw=true" alt="" width="375"><figcaption></figcaption></figure></div>

To put buttons 1 and 2 on WEST and SOUTH, enable **CONTROLS > ROTATE BUTTONS** (all emulators):

<table><thead><tr><th width="222.75">RetroBat controller</th><th>Master System</th></tr></thead><tbody><tr><td>WEST</td><td>1</td></tr><tr><td>SOUTH</td><td>2</td></tr></tbody></table>

<div align="left"><figure><img src="https://github.com/RetroBat-Official/retrobat-tattoos/blob/main/default/mastersystem_rotate.png?raw=true" alt="" width="375"><figcaption></figcaption></figure></div>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (804).png" alt=""><figcaption></figcaption></figure></div>

### Hotkeys

libretro cores use the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

Mesen, Mednafen, ares, jgenesis and BizHawk use the RetroBat hotkeys:

| Action               | Controller         | Keyboard    |
| -------------------- | ------------------ | ----------- |
| Exit                 | HOTKEY + START     | `Esc`       |
| Pause                | HOTKEY + SOUTH     | `P`         |
| Save state           | HOTKEY + WEST      | `F2`        |
| Load state           | HOTKEY + NORTH     | `F4`        |
| Previous / next slot | HOTKEY + Down / Up | `F6` / `F7` |
| Rewind (if enabled)  | HOTKEY + Left      | `Backspace` |
| Fast forward (hold)  | HOTKEY + Right     | `L`         |
| Screenshot           | HOTKEY + R3        | `F8`        |
| Fullscreen           | HOTKEY + L3        | `F`         |

jgenesis has no screenshot hotkey.

BlastEm has its own hotkeys:

| Action                | Controller            | Keyboard          |
| --------------------- | --------------------- | ----------------- |
| Exit                  | HOTKEY + START        | `Esc`             |
| BlastEm menu          | HOTKEY + SOUTH        | `F1`              |
| Pause                 | HOTKEY + L3           | `P`               |
| Save state            | HOTKEY + WEST         | `F2`              |
| Load state            | HOTKEY + NORTH        | `F4`              |
| Slower / faster speed | HOTKEY + Left / Right | `Backspace` / `L` |
| Screenshot            | HOTKEY + R3           | `F8`              |

With Kega Fusion, only HOTKEY + START (exit) is set up: save states are made from its menu.

## Folders

<table><thead><tr><th width="302.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores, Mesen, Mednafen, Kega Fusion: game saves</td><td><code>saves\mastersystem</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\mastersystem\libretro.&#x3C;core</code></p><p>(e.g. <code>saves\mastersystem\libretro.genesis_plus_gx</code>)</p></td></tr><tr><td>Mesen: save states</td><td><code>saves\mastersystem\mesen\SaveStates</code></td></tr><tr><td>Mednafen: save states</td><td><code>saves\mastersystem\mednafen\sstates</code></td></tr><tr><td>Kega Fusion: save states</td><td><code>saves\mastersystem\kega-fusion\sstates</code></td></tr><tr><td>ares: game saves and save states</td><td><code>saves\mastersystem\ares</code></td></tr><tr><td>BlastEm: game saves and save states</td><td><code>saves\mastersystem\blastem\&#x3C;game name></code></td></tr><tr><td>jgenesis: game saves</td><td><code>saves\mastersystem\jgenesis</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\mastersystem\bizhawk</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>Cheats</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\jgenesis</code> (jgenesis)</p><p><code>cheats\bizhawk\mastersystem</code> (BizHawk)</p></td></tr><tr><td>Screenshots</td><td><p><code>screenshots\mesen</code></p><p><code>screenshots\mednafen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\kega-fusion</code></p><p><code>screenshots\bizhawk\mastersystem</code></p><p><code>screenshots</code> (BlastEm)</p></td></tr></tbody></table>

## Guides

### Light Phaser

Several games use the Light Phaser gun (Operation Wolf, Rambo III, Gangster Town, Shooting Gallery, Safari Hunt, Wanted, Assault City…). Enable **GUNS > ENABLE GUN** with one of these emulators:

<table><thead><tr><th width="235.25">Emulator</th><th>Settings</th></tr></thead><tbody><tr><td>genesis_plus_gx core</td><td><strong>GUNS > SHOW CROSSHAIR</strong></td></tr><tr><td>gearsystem core</td><td><strong>GUNS > SHOW CROSSHAIR</strong></td></tr><tr><td>Mesen</td><td><strong>GUNS > GUN PORT</strong> (port 1 by default), <strong>CONTROLLER IN OTHER PORT</strong> (Operation Wolf grenades), <strong>SHOW CROSSHAIR</strong></td></tr><tr><td>BizHawk</td><td>Right click: grenades (Operation Wolf)</td></tr></tbody></table>

For more details, see the [**Lightguns**](../../../../controllers/supported-controllers/lightguns/) page.

### 3D glasses (SegaScope 3-D)

3D games (Space Harrier 3-D, Zaxxon 3-D, OutRun 3-D, Missile Defense 3-D, Maze Hunter 3-D, Blade Eagle 3-D, Poseidon Wars 3-D) show one picture for each eye, one after the other. Without the glasses, the picture flickers.

With the gearsystem core, choose **VIDEO > 3D GLASSES > LEFT EYE** or **RIGHT EYE**: only one eye's picture is shown, without flicker.



### FM chip

The Mark III FM Sound Unit (built into the Japanese Master System) plays richer music in compatible games (Phantasy Star, Ys, Wonder Boy III, OutRun…).

<table><thead><tr><th width="246.5">Emulator</th><th>Option</th></tr></thead><tbody><tr><td>genesis_plus_gx core</td><td><strong>AUDIO > ENABLE FM CHIP</strong></td></tr><tr><td>picodrive core</td><td><strong>AUDIO > FM CHIP</strong> (off by default)</td></tr><tr><td>gearsystem core</td><td><strong>AUDIO > DISABLE FM CHIP</strong> (chip on by default)</td></tr><tr><td>jgenesis</td><td><strong>AUDIO > ENABLE FM CHIP</strong> (on by default)</td></tr><tr><td>Mesen</td><td><strong>AUDIO > ENABLE FM CHIP</strong> (on by default)</td></tr><tr><td>Mednafen</td><td><strong>AUDIO > ENABLE FM SOUND</strong></td></tr><tr><td>BizHawk</td><td><strong>AUDIO > ENABLE FM CHIP</strong></td></tr></tbody></table>

### Other controllers (paddle, Sports Pad)

A few Japanese games are played with the paddle (Alex Kidd BMX Trial, Woody Pop, Galactic Protector) and a few others with the Sports Pad, a trackball (Great Ice Hockey). Choose the controller in **CONTROLS > CONTROLLER TYPE**:

<table><thead><tr><th width="229">Emulator</th><th>Controllers</th></tr></thead><tbody><tr><td>genesis_plus_gx core</td><td><strong>JOYPAD 2 BUTTONS</strong> (default), <strong>JOYPAD 2 BUTTONS + MASTER-TAP</strong> (multiplayer), <strong>LIGHT PHASER</strong>, <strong>PADDLE CONTROL</strong>, <strong>SPORTS PAD</strong>, <strong>GRAPHIC BOARD</strong> (drawing tablet)</td></tr><tr><td>gearsystem core</td><td><strong>SEGA MS/GG</strong>, <strong>SEGA LIGHT PHASER</strong>, <strong>PADDLE CONTROL</strong>, <strong>SPORTS PAD</strong></td></tr></tbody></table>

### Black border on the left

Many Master System games leave a black column on the left edge of the screen, as on the real console. To hide it:

<table><thead><tr><th width="255.25">Emulator</th><th>Option</th></tr></thead><tbody><tr><td>genesis_plus_gx core</td><td><strong>VIDEO > HIDE MASTER SYSTEM BORDERS</strong> (<strong>LEFT ONLY</strong> or <strong>LEFT AND RIGHT</strong>)</td></tr><tr><td>gearsystem core</td><td><strong>EMULATION > HIDE LEFT BAR</strong> (<strong>AUTO</strong> or <strong>ALWAYS</strong>)</td></tr><tr><td>jgenesis</td><td><strong>VISUAL RENDERING > CROP LEFT</strong></td></tr></tbody></table>

### Other useful options

<table><thead><tr><th>Emulator</th><th width="233.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td>genesis_plus_gx, picodrive, gearsystem cores, jgenesis, Mesen</td><td><strong>NO SPRITE LIMIT</strong></td><td>Removes flicker when many objects are on screen.</td></tr><tr><td>picodrive core</td><td><strong>EMULATION > MASTER SYSTEM ROM MAPPING</strong></td><td>Change it only if a game (often Korean) does not start.</td></tr><tr><td>genesis_plus_gx core</td><td><strong>VIDEO > EMULATED VIDEO SIGNAL</strong></td><td>Mimics the picture of a composite, S-Video or RGB output.</td></tr><tr><td>gearsystem core</td><td><strong>EMULATION > FORCE SYSTEM</strong></td><td>Runs the game as on a Master System, whatever its extension.</td></tr><tr><td>BlastEm</td><td><strong>EMULATION > CONSOLE MODEL</strong></td><td>Master System 1 or 2.</td></tr><tr><td>jgenesis, Mesen</td><td><strong>EMULATION > CONSOLE MODEL</strong> / <strong>CONSOLE REVISION</strong></td><td>Master System 1 or 2.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="314">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The Light Phaser does not work</td><td>Enable <strong>GUNS > ENABLE GUN</strong> with genesis_plus_gx, gearsystem, Mesen or BizHawk.</td></tr><tr><td>The picture flickers in a 3D game</td><td>See <a href="master-system-mark-iii.md#id-3d-glasses-segascope-3-d"><strong>3D glasses</strong></a>.</td></tr><tr><td>A black column shows on the left</td><td>See <a href="master-system-mark-iii.md#black-border-on-the-left"><strong>Black border on the left</strong></a>.</td></tr><tr><td>A Korean game does not start</td><td>Try picodrive and change <strong>MASTER SYSTEM ROM MAPPING</strong>.</td></tr><tr><td>A game does not start with fbneo</td><td>fbneo only reads romsets in the FBNeo format: use genesis_plus_gx.</td></tr><tr><td>A <code>.gg</code> or <code>.sg</code> game does not show up</td><td>Game Gear and SG-1000 games go in <code>roms\gamegear</code> and <code>roms\sg1000</code>.</td></tr></tbody></table>
