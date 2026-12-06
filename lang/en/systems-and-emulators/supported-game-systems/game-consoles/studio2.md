---
description: RCA
---

# RCA Studio II

<div align="left"><figure><picture><source srcset="../../../.gitbook/assets/studio2-w.png" media="(prefers-color-scheme: dark)"><img src="../../../.gitbook/assets/studio2.png" alt="" width="375"></picture><figcaption></figcaption></figure></div>

## Presentation

The **RCA Studio II** is a home console released in the United States in January 1977 by RCA, at $149.95. It came out of the work of engineer Joseph Weisbecker, who had designed the COSMAC 1802 microprocessor at RCA. It is one of the very first programmable cartridge consoles, right after the Fairchild Channel F.

The console has no controllers: two ten-key keypads (0 to 9) are built into the case, one per player. The picture is black and white, 64 × 32 dots, at a time when competitors were moving to color. Five games are built into the console (Addition, Bowling, Doodle, Freeway, Patterns), and RCA released about ten cartridges: Space War, Tennis / Squash, Baseball, Speedway / Tag, Gunfighter / Moonship Battle, Blackjack, Bingo…

Sales were poor and RCA dropped the console after Christmas 1977. Compatible versions with detachable controllers were sold in Europe and Australia as the **MPT-02**, including Hanimex's **Jeu TV Programmable** in France.

{% embed url="https://en.wikipedia.org/wiki/RCA_Studio_II" %}

## At a glance

<table><thead><tr><th width="247.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\studio2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.st2 .bin .rom .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>studio2.zip</code></td></tr><tr><td><strong>Controller configuration</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator to choose?

Both emulators are MAME: they read the same games and the same BIOS.

<table><thead><tr><th width="145.25">Emulator</th><th width="131.5">For whom?</th><th width="273.75">Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>Save states, netplay, RetroArch shaders and options.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, with its own menu.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**If in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="135.25">File</th><th width="154.5">Folder</th><th width="276.5">Content</th><th>Required</th></tr></thead><tbody><tr><td><code>studio2.zip</code></td><td><code>bios</code></td><td>Console ROM: <code>84932.ic11</code>, <code>84933.ic12</code>, <code>85456.ic13</code>, <code>85457.ic14</code></td><td>Yes</td></tr><tr><td><code>studio2.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list (softlist), for <code>.zip</code> / <code>.7z</code> games</td><td>Included with RetroBat</td></tr></tbody></table>

RetroBat checks for both files (missing BIOS check).

Content of `studio2.zip` (MAME CRC32):

```
studio2.zip
- 84932.ic11  283b7e65
- 84933.ic12  a396b77c
- 85456.ic13  d25cf97f
- 85457.ic14  74aa724f
```

## Which game format?

<table><thead><tr><th width="154">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartridge in MAME format (<code>studio2</code> software list). The file name must be MAME's name, unchanged: for example <code>tennis.zip</code> for Tennis / Squash, <code>spacewar.zip</code> for Space War. RetroBat gives this name to MAME, which finds the cartridge in its list.</td></tr><tr><td><strong>.st2</strong>, <strong>.bin</strong>, <strong>.rom</strong></td><td>Raw cartridge dump (<code>.st2</code>: format of the Emma 02 emulator). The file is passed as is to MAME, its name does not matter.</td></tr></tbody></table>

The MAME list holds RCA's cartridges, those of the MPT-02 clones and about fifteen recent homebrew games (Asteroids, Berzerk, Combat, Invaders, Kaboom, Pacman…).

## Controls

RetroBat automatically configures controllers for both emulators: one controller per player, each one replaces that player's ten-key keypad.

The Studio II keys are laid out like this:

```
1  2  3
4  5  6
7  8  9
   0
```

The D-pad uses keys 2, 4, 6 and 8, which are the directions in most games. The buttons use the other keys:

<table><thead><tr><th width="265.25">RetroBat controller</th><th>Studio II</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>Keys <strong>2</strong> (up), <strong>4</strong> (left), <strong>6</strong> (right), <strong>8</strong> (down)</td></tr><tr><td>SOUTH</td><td>Key <strong>5</strong></td></tr><tr><td>EAST</td><td>Key <strong>0</strong></td></tr><tr><td>WEST</td><td>Key <strong>1</strong></td></tr><tr><td>NORTH</td><td>Key <strong>3</strong></td></tr><tr><td>L1</td><td>Key <strong>7</strong></td></tr><tr><td>R1</td><td>Key <strong>9</strong></td></tr><tr><td>L2, R2 (controller 1)</td><td>Keys <strong>5</strong> and <strong>0</strong> of player 2's keypad, for games that need them in single player</td></tr><tr><td>START (controller 1)</td><td><strong>Clear</strong></td></tr></tbody></table>

Before playing, most games ask for a key to choose a variant or the number of players (for example 1 or 2). The cartridge manual gives the keys.

### Keyboard

The PC keyboard works too:

<table><thead><tr><th width="309">PC keyboard</th><th>Studio II</th></tr></thead><tbody><tr><td>Q W E / A S D / Z X C, left Alt</td><td>Player 1: keys 1 to 9, then 0</td></tr><tr><td>Numeric keypad</td><td>Player 2: keys 0 to 9</td></tr><tr><td>F3</td><td>Clear</td></tr></tbody></table>

### Hotkeys

**libretro: mame** uses the RetroArch hotkeys, **mame64** the common RetroBat hotkeys. For more details, see the [**Hotkeys**](../../../navigation/hotkeys.md) page.

With **libretro: mame**, **START + SOUTH** opens the MAME menu.

## Folders

| Content                                 | Folder                        |
| --------------------------------------- | ----------------------------- |
| libretro: mame: save states             | `saves\studio2\libretro.mame` |
| MAME: save states                       | `saves\mame\states`           |
| MAME, libretro: mame: key configuration | `saves\mame\cfg`              |
| Screenshots                             | `screenshots`                 |

## Guides

### Other useful options

<table><thead><tr><th width="158.25">Emulator</th><th width="197.75">Option</th><th>Effect</th></tr></thead><tbody><tr><td>libretro: mame, mame64</td><td><strong>EMULATION > FORCE SOFTLIST</strong></td><td><strong>RCA Studio II cartridges</strong>: sends every game through the MAME list, even a <code>.bin</code>. Keep it on <strong>NO</strong>: RetroBat chooses by itself from the game format.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="341.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>A <code>.zip</code> game does not start</td><td>The file does not have the cartridge's MAME name. Rename it (for example <code>tennis.zip</code>), or extract the ROM and keep it as <code>.bin</code>.</td></tr><tr><td>No game starts</td><td>The BIOS is missing: add <code>studio2.zip</code> to the <code>bios</code> folder.</td></tr><tr><td>With libretro: mame, the MAME menu opens in game, and the game gets Clear and key 5</td><td>START + SOUTH is the MAME menu hotkey: do not press both buttons together while playing.</td></tr></tbody></table>
