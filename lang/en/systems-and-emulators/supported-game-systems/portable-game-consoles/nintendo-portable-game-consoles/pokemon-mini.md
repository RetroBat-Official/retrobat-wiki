---
description: Nintendo
---

# Pokémon Mini

<div align="left"><figure><img src="../../../../.gitbook/assets/image (830).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Pokémon Mini** is Nintendo's smallest cartridge console, released in 2001. Its small black and white screen comes with a rumble motor, a shake sensor (you sometimes have to shake the console), a clock and an infrared port for two-player games.

About ten games were released, all based on Pokémon: Pokémon Party Mini (sold with the console), Pokémon Pinball Mini, Pokémon Puzzle Collection, Pokémon Zany Cards, Pokémon Race Mini, Pichu Bros. Mini, Togepi's Great Adventure, Pokémon Tetris…

{% embed url="https://en.wikipedia.org/wiki/Pok%C3%A9mon_Mini" %}

## At a glance

<table><thead><tr><th width="242.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\pokemini</code></td></tr><tr><td><strong>Extensions</strong></td><td>.min .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: pokemini</td></tr><tr><td><strong>BIOS</strong></td><td><code>bios.min</code> (optional)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>Yes</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Yes</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I choose?

There is a single emulator: the **libretro: pokemini** core (PokeMini). It reads all games, reproduces rumble and shaking, and supports RetroAchievements.

## BIOS

<table><thead><tr><th width="193.25">File</th><th width="127">Folder</th><th>Used by</th></tr></thead><tbody><tr><td><code>bios.min</code></td><td><code>bios</code></td><td>libretro: pokemini (optional)</td></tr></tbody></table>

The core includes a free BIOS that is enough for all games. The real BIOS, `bios.min`, adds the console startup screen and the clock setting.

RetroBat checks for `bios.min` and reports it as optional when it is missing.

## Which game format?

Games are `.min` files, which can be compressed as `.zip` or `.7z`.

## Controls

RetroBat sets up the controller automatically.

<table><thead><tr><th width="250.25">RetroBat controller</th><th>Pokémon Mini</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>NORTH</td><td>Turbo A</td></tr><tr><td>R1</td><td>C</td></tr><tr><td>L1</td><td>Shake the console</td></tr><tr><td>SELECT</td><td>Power button</td></tr></tbody></table>

The **C** button opens the menu in most games. The **Power** button puts the console to sleep or wakes it up. When a game asks you to shake the console, press **L1**.

### Rumble

**CONTROLS > RUMBLE LEVEL** sets the controller rumble and the screen shaking that replaces it. Both are on by default.

### Hotkeys

The core uses the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

## Folders

<table><thead><tr><th width="285.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\pokemini</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>Game saves (<code>.eep</code>)</td><td><code>saves\pokemini</code></td></tr><tr><td>Save states</td><td><code>saves\pokemini\libretro.pokemini</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Display

The Pokémon Mini screen is small (96 × 64 pixels) and slow: pictures leave a trail, and many games use it to show grey. The core reproduces it.

<table><thead><tr><th width="340.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>OUTPUT RESOLUTION</strong></td><td>Enlarges the picture in the core (4X by default). The LCD grid is only drawn from 2X.</td></tr><tr><td><strong>VISUAL RENDERING > COLOR PALETTE</strong></td><td>Screen colors (green, blue, red, sepia…).</td></tr><tr><td><strong>VISUAL RENDERING > LCD BRIGHTNESS</strong>, <strong>LCD CONTRAST</strong></td><td>Adjust the screen, like the console contrast wheel.</td></tr><tr><td><strong>VIDEO > 60HZ MODE</strong></td><td>On by default. The console shows 72 frames per second: this mode drops one in six to avoid tearing on a 60 Hz display. Turn it off on a 72 Hz or faster display.</td></tr><tr><td><strong>AUDIO > AUDIO FILTER</strong></td><td>Softens the sharp sound of the speaker.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="331.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The picture leaves a trail</td><td>That is the effect of the original screen, reproduced by the core.</td></tr><tr><td>The game asks you to shake the console</td><td>Press <strong>L1</strong>.</td></tr><tr><td>The screen shakes</td><td>The core uses it to replace rumble. Adjust <strong>RUMBLE LEVEL</strong>.</td></tr></tbody></table>
