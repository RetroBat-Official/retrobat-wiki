---
description: Bandai
---

# WonderSwan

<div align="left"><figure><img src="../../../../.gitbook/assets/image (794).png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **WonderSwan** is a Bandai handheld console released in March 1999, in Japan only. It was designed by Koto Laboratory, the company of Gunpei Yokoi, the creator of the Game Boy. Small, light and very power-efficient (a single AA battery), it has a monochrome screen and can be held horizontally or vertically: it has two D-pads (**X** and **Y**) and two buttons, **A** and **B**.

Its monochrome library has about a hundred games: Gunpey, Klonoa: Moonlight Museum, Makaimura, Rockman & Forte: Mirai kara no Chōsensha, Judgement Silversword, Digimon Adventure… The **WonderSwan Color** succeeded it in 2000 and has its own system in RetroBat (see the [**WonderSwan Color**](wonderswan-color.md) page).

{% embed url="https://en.wikipedia.org/wiki/WonderSwan" %}

## At a glance

<table><thead><tr><th width="250.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\wswan</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ws .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mednafen_wswan</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>libretro core, BizHawk; Mednafen and ares with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro core, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>No (single-player console, link cable not emulated)</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                                | For whom?      | Strengths                                                                                                                                                               | Limits                                          |
| --------------------------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| **libretro: mednafen\_wswan** (default) | Everyone       | Beetle WonderSwan, the libretro version of Mednafen's WonderSwan emulation: reliable, screen and button rotation for vertical games, color palettes, RetroAchievements. | —                                               |
| **mednafen** (standalone)               | Mednafen users | Same emulation as the core, with autofire buttons and a vertical layout.                                                                                                | No RetroAchievements. Save states with hotkeys. |
| **ares**                                | Purists        | Very accurate emulation, with the console's boot ROM.                                                                                                                   | No RetroAchievements. Save states with hotkeys. |
| **bizhawk: Cygne**                      | BizHawk users  | Mednafen's emulation in BizHawk, RetroAchievements, save states in the RetroBat menu.                                                                                   | —                                               |

**If in doubt, keep libretro: mednafen\_wswan.**

## BIOS

No BIOS is needed. ares has the console's boot ROM built in.

## Which game format?

Games are `.ws` files, possibly compressed as `.zip` or `.7z` (one game per archive). All emulators read them.

### WonderSwan or WonderSwan Color?

RetroBat has two systems, `wswan` and `wswanc`, with the same emulators. Put `.ws` games in `roms\wswan` and `.wsc` games in `roms\wswanc`.

* With the libretro cores, Mednafen and BizHawk, the emulator chooses the console from the game.
* With **ares**, the system chooses the emulated console: `wswan` emulates the monochrome WonderSwan and only reads `.ws` files.

## Controls

RetroBat configures controllers automatically. The console has two D-pads, **X** (the directions of horizontal games) and **Y**, two buttons, **A** and **B**, and a **Start** button.

Horizontal games (most games):

| RetroBat controller | libretro cores                | mednafen     | ares    | bizhawk |
| ------------------- | ----------------------------- | ------------ | ------- | ------- |
| D-pad               | X pad                         | X pad        | X pad   | X pad   |
| Left stick          | —                             | Y pad        | —       | —       |
| EAST                | A                             | A            | A       | A       |
| SOUTH               | B                             | B            | B       | B       |
| NORTH               | —                             | A (autofire) | —       | —       |
| WEST                | —                             | B (autofire) | —       | —       |
| START               | Start                         | Start        | Start   | Start   |
| SELECT              | Screen rotation (manual mode) | —            | —       | —       |
| L1                  | Y left                        | —            | Y up    | Y left  |
| R1                  | Y right                       | —            | Y down  | Y right |
| L2                  | Y down                        | —            | Y right | Y down  |
| R2                  | Y up                          | —            | Y left  | Y up    |

Vertical games (console turned a quarter turn): the Y pad is the D-pad, the X pad becomes the buttons.

| RetroBat controller                     | libretro cores (portrait) | mednafen (BUILT-IN (VERTICAL))             | bizhawk |
| --------------------------------------- | ------------------------- | ------------------------------------------ | ------- |
| D-pad                                   | Y pad                     | Y pad                                      | Y pad   |
| Face buttons (SOUTH, EAST, WEST, NORTH) | X pad                     | A (EAST), B (SOUTH), A' (NORTH), B' (WEST) | X pad   |
| Right stick                             | —                         | X pad                                      | —       |
| L1                                      | A                         | —                                          | —       |
| R1                                      | B                         | —                                          | —       |
| START                                   | Start                     | Start                                      | Start   |

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. Mednafen, ares and BizHawk use the common RetroBat hotkeys (save and load state, screenshot, fast forward…). See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="317.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\wswan</code></td></tr><tr><td>libretro core, Mednafen: game saves</td><td><code>saves\wswan</code></td></tr><tr><td>libretro core: save states</td><td><code>saves\wswan\libretro.mednafen_wswan</code></td></tr><tr><td>Mednafen: save states</td><td><code>saves\wswan\mednafen\sstates</code></td></tr><tr><td>ares: game saves and save states</td><td><code>saves\wswan\ares</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\wswan\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\wswan\bizhawk\sstates\Cygne</code></td></tr><tr><td>Screenshots (Mednafen, ares, BizHawk)</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\bizhawk\wswan</code></p></td></tr></tbody></table>

## Guides

### Vertical games

Some games are played with the console turned (Gunpey, Judgement Silversword…): the picture and the buttons must rotate.

* libretro core: **VIDEO > SCREEN ROTATION**. **MANUAL** (default): SELECT rotates the screen and the buttons. **PORTRAIT** or **LANDSCAPE** fixes the orientation. **CONTROLS > ROTATE CONTROLS** follows the screen orientation, unless you force it.
* Mednafen: **CONTROLS > CONTROLLER TYPE > BUILT-IN (VERTICAL)**.
* ares: screen orientation in the ares menu.

### Console language

The console stores a language (English or Japanese) in its memory. Only Digimon Tamers - Battle Spirit is known to read it. RetroBat sets **English** by default:

* libretro core: **EMULATION > CONSOLE LANGUAGE** (with a recent core);
* Mednafen: **EMULATION > LANGUAGE**;
* BizHawk: **EMULATION > CONSOLE LANGUAGE**.

### RetroAchievements

WonderSwan and WonderSwan Color games are in the same RetroAchievements category. The mednafen\_wswan core and BizHawk are compatible. For more details, see the [**RetroAchievements**](../../../../advanced-features/retroachievements.md) page.

### Other useful options

<table><thead><tr><th width="124.5">Emulator</th><th width="241">Option</th><th>Effect</th></tr></thead><tbody><tr><td>libretro core</td><td><strong>VISUAL RENDERING > COLOR PALETTE</strong></td><td>Colors of monochrome games: <strong>GRAYSCALE</strong> (default), screen of the WonderSwan, the WonderSwan Color, the SwanCrystal, the Game Boy…</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="349">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The picture lies on its side, or the directions are a quarter turn off</td><td>Vertical game: see <a href="wonderswan.md#vertical-games"><strong>Vertical games</strong></a>.</td></tr><tr><td>A game does not start with ares</td><td>It is a WonderSwan Color game (<code>.wsc</code>): put it in <code>roms\wswanc</code>.</td></tr><tr><td>A game offers a two-player mode with a link cable</td><td>No emulator emulates the link cable between two consoles.</td></tr></tbody></table>
