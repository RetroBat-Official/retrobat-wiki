---
description: Discrete Integrated Circuit Emulator
---

# Dice

<div align="left"><figure><img src="../../../.gitbook/assets/image (901).png" alt="" width="128"><figcaption></figcaption></figure></div>

## Overview

**DICE** (Discrete Integrated Circuit Emulator) emulates the very first arcade games, released between 1972 and 1977. These cabinets have no processor: the game is wired from dozens of logic chips, and DICE simulates each of them. They include **Pong** (Atari, 1972), Space Race, Gotcha, Breakout and Quadrapong, a four-player game.

In RetroBat, DICE is a libretro core, a port of the original DICE.

{% embed url="https://docs.libretro.com/library/dice/#compatibility" %}

## At a glance

<table><thead><tr><th width="251.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\dice</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .dmy</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: dice</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="139">Emulator</th><th width="108.5">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: dice</strong> (default)</td><td>Everyone</td><td>The only emulator for these games, including those MAME does not support.</td><td>No save states. Needs a fairly fast processor.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="149">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dmy</strong></td><td>Launcher file for a game without ROM (Pong, Breakout…). These games are fully simulated by DICE: a small file named after the game is all it takes.</td></tr><tr><td><strong>.zip</strong></td><td>Romset of a game that has a ROM on its board (Jet Fighter, Stunt Cycle…).</td></tr></tbody></table>

The `.dmy` files can be downloaded from the **dummy\_files** folder of the dice-libretro repository (link above). A `.dmy` can also be stored in a `.zip` of the same name (`pong.zip` holding `pong.dmy`), as some romset managers suggest.

The file name must be exactly the one in the list:

| Game           | File           | Publisher | Year | ROM? |
| -------------- | -------------- | --------- | ---- | ---- |
| Anti-Aircraft  | `antiaircraft` | Atari     | 1975 | Yes  |
| Attack         | `attack`       | Exidy     | 1977 | Yes  |
| Breakout       | `breakout`     | Atari     | 1976 | No   |
| Clean Sweep    | `cleansweep`   | Ramtek    | 1974 | Yes  |
| Crash 'N Score | `crashnscore`  | Atari     | 1975 | Yes  |
| Crossfire      | `crossfire`    | Atari     | 1975 | No   |
| Gotcha         | `gotcha`       | Atari     | 1973 | No   |
| Hi-Way         | `hiway`        | Atari     | 1975 | No   |
| Indy 4         | `indy4`        | Atari     | 1976 | Yes  |
| Jet Fighter    | `jetfighter`   | Atari     | 1975 | Yes  |
| Pin Pong       | `pinpong`      | Atari     | 1974 | No   |
| Pong           | `pong`         | Atari     | 1972 | No   |
| Pong Doubles   | `pongdoubles`  | Atari     | 1973 | No   |
| Quadrapong     | `quadrapong`   | Atari     | 1974 | No   |
| Rebound        | `rebound`      | Atari     | 1974 | No   |
| Shark Jaws     | `sharkjaws`    | Atari     | 1975 | Yes  |
| Space Race     | `spacerace`    | Atari     | 1973 | No   |
| Steeplechase   | `steeplechase` | Atari     | 1975 | Yes  |
| Stunt Cycle    | `stuntcycle`   | Atari     | 1976 | Yes  |
| TV Basketball  | `tvbasketball` | Midway    | 1974 | No   |
| Wipe Out       | `wipeout`      | Ramtek    | 1974 | Yes  |

Game without ROM: `pong.dmy`. Game with ROM: `jetfighter.zip`.

## Controls

RetroBat sets up controllers automatically. Each player uses their own controller (up to four for Quadrapong).

<table><thead><tr><th width="247.75">RetroBat controller</th><th>Cabinet</th></tr></thead><tbody><tr><td>D-pad / left stick</td><td>Joystick, paddle</td></tr><tr><td>SOUTH</td><td>Button 1</td></tr><tr><td>EAST</td><td>Button 2</td></tr><tr><td>WEST</td><td>Button 3</td></tr><tr><td>L1</td><td>1-dollar coin</td></tr><tr><td>SELECT</td><td>Coin</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

The paddles of Pong or Breakout were rotary knobs. With the D-pad, the paddle moves at a fixed speed; with the left stick, the speed follows how far the stick is pushed.

The mouse can also drive the paddle of player 1: open the RetroArch menu (HOTKEY + SOUTH), then **Core Options > Input**, and turn on **Use Mouse Pointer For Paddle 1**. The same options set the paddle sensitivity and the DIP switches of the cabinets.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="284">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="281.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td>Check the file name: it must be exactly the one in the list (<code>pong.dmy</code>, <code>jetfighter.zip</code>).</td></tr><tr><td>The game slows down or the sound crackles</td><td>DICE simulates every chip of the cabinet: it needs a fast processor. Close other programs.</td></tr><tr><td>Pong does not react to the stick</td><td>The paddle moves with the left stick or the D-pad (up / down for Pong, left / right for Breakout).</td></tr></tbody></table>
