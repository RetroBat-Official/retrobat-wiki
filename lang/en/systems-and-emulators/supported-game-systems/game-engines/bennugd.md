# BennuGD

<div align="left"><figure><img src="../../../.gitbook/assets/image (900).png" alt="" width="188"><figcaption></figcaption></figure></div>

## Overview

**BennuGD** is a free engine for making 2D games. It descends from Fenix, itself inspired by DIV Games Studio, a game-making tool from the 1990s. Games are written in a C-like language, then compiled into a file that the engine runs. The best-known BennuGD game is **Streets of Rage Remake**, a fan remake of the Sega series.

In RetroBat, BennuGD is a libretro core, a port of the original engine.

{% embed url="https://www.bennugd.org/index.html" %}

## At a glance

<table><thead><tr><th width="250.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\bennugd</code></td></tr><tr><td><strong>Extensions</strong></td><td>.dat .dcb</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: bennugd</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="178">Emulator</th><th width="104">For whom?</th><th width="198">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: bennugd</strong> (default)</td><td>Everyone</td><td>The only engine of the system.</td><td>No save states. Only the original BennuGD modules are included.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="135.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dcb</strong></td><td>Game compiled by BennuGD.</td></tr><tr><td><strong>.dat</strong></td><td>Compiled game, under another name (<code>SorR.dat</code> for Streets of Rage Remake).</td></tr></tbody></table>

The game file alone is not enough: it needs the other game files (graphics, sounds, music). Copy **the whole game folder** into `roms\bennugd`, for example `roms\bennugd\SorR\SorR.dat`.

If EmulationStation shows other `.dat` files of the folder, hide them in the game list.

## Controls

RetroBat sets up controllers automatically. BennuGD presents each controller to the game as a joystick (12 buttons and a D-pad); the keyboard is passed on too.

The game decides which key does what: if the controller does not respond as expected, set the keys in the game's options menu.

### Options

<table><thead><tr><th width="300.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>EMULATION > FRAME LIMIT</strong></td><td>Forces the frame limiter, for a game that runs too fast.</td></tr><tr><td><strong>VISUAL RENDERING > VIDEO SCALER</strong></td><td>Image scaling filter (2X, 2X HQ, scanlines…).</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="300.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="307.75">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td>Files are missing next to the <code>.dat</code> or <code>.dcb</code>: copy the whole game folder.</td></tr><tr><td>The game does not start although all its files are there</td><td>It uses a module that is not in the core (only the original BennuGD modules are included).</td></tr><tr><td>The controller does nothing</td><td>Set the keys in the game's options menu.</td></tr><tr><td>The game runs too fast</td><td>Turn on <strong>FRAME LIMIT</strong>.</td></tr></tbody></table>
