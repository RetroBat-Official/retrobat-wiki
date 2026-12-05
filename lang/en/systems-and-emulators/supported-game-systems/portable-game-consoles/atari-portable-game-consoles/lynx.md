---
description: Atari
---

# Lynx

<div align="left"><figure><img src="../../../../.gitbook/assets/image (801).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Overview

The **Lynx** is Atari's handheld console, released in 1989 and designed by Epyx (the creators of the Amiga). It is the first handheld with a backlit color screen. It can be held both ways (for left-handed players), and up to 8 consoles can be linked with the **ComLynx** cable for multiplayer. It was discontinued in 1995.

Its library has about 80 games: California Games, Chip's Challenge, Blue Lightning, Klax, Gauntlet: The Third Encounter, Rampart, Todd's Adventures in Slime World, Shanghai, Warbirds, Ninja Gaiden…

{% embed url="https://en.wikipedia.org/wiki/Atari_Lynx" %}

## At a glance

<table><thead><tr><th width="231.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\lynx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.lnx .o .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mednafen_lynx</td></tr><tr><td><strong>BIOS</strong></td><td><code>lynxboot.img</code> (required, except for handy)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, BizHawk, Mednafen (hotkeys)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro cores, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores mednafen_lynx and gearlynx</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="161.75">Emulator</th><th width="147.75">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: mednafen_lynx</strong> (default)</td><td>Everyone</td><td>Beetle Lynx (Handy in Mednafen): very compatible, automatic rotation of vertical games, optional forced 60 Hz, RetroAchievements.</td><td>BIOS required.</td></tr><tr><td><strong>libretro: handy</strong></td><td>Handy users</td><td>Starts without BIOS, LCD ghosting effect, 24-bit colors.</td><td>No netplay.</td></tr><tr><td><strong>libretro: holani</strong></td><td>Curious players</td><td>Recent and accurate emulator.</td><td>No options. No netplay.</td></tr><tr><td><strong>libretro: gearlynx</strong></td><td>Multiplayer</td><td>ComLynx: 2 to 4 linked consoles on one screen, one controller per player.</td><td>BIOS required. With ComLynx: no save states and no achievements.</td></tr><tr><td><strong>mednafen</strong></td><td>Mednafen users</td><td>Standalone emulator, audio filter.</td><td>Save states with hotkeys.</td></tr><tr><td><strong>bizhawk: Handy</strong></td><td>BizHawk users</td><td>RetroAchievements, save states in the RetroBat menu.</td><td>—</td></tr></tbody></table>

**If in doubt, keep libretro: mednafen\_lynx.**

## BIOS

<table><thead><tr><th width="137.75">File</th><th width="69">Folder</th><th width="338.75">MD5</th><th>Used by</th></tr></thead><tbody><tr><td><code>lynxboot.img</code></td><td><code>bios</code></td><td>fcd403db69f54290b51035d82f835e7b</td><td>All emulators (optional for handy)</td></tr></tbody></table>

The file must have exactly this name.

## Which game format?

<table><thead><tr><th width="185.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.lnx</strong></td><td>Cartridge image with a header (game name, size, screen orientation). Prefer this format.</td></tr><tr><td><strong>.o</strong></td><td>Homebrew program.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed game (one game per archive).</td></tr></tbody></table>

## Controls

RetroBat sets up controllers automatically for all emulators.

<table><thead><tr><th width="205.25">RetroBat controller</th><th>Lynx</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>L1</td><td>Option 1</td></tr><tr><td>R1</td><td>Option 2</td></tr><tr><td>START</td><td>Pause</td></tr><tr><td>SELECT</td><td>Rotate the screen (handy, and mednafen_lynx with rotation set to <strong>MANUAL</strong>)</td></tr></tbody></table>

Vertical games (Gauntlet: The Third Encounter, Klax…) are played with the console turned: mednafen\_lynx, handy and gearlynx rotate the screen and the controls by themselves (default setting of **SCREEN ROTATION**).

### Hotkeys

libretro cores use the standard RetroArch hotkeys. Mednafen and BizHawk use the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="261.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\lynx</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>libretro cores: game saves</td><td><code>saves\lynx</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\lynx\libretro.&#x3C;core></code></p><p>(e.g. <code>saves\lynx\libretro.mednafen_lynx</code>)</p></td></tr><tr><td>Mednafen: save states</td><td><code>saves\lynx\mednafen\sstates</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\lynx\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\lynx\bizhawk\sstates\Handy</code></td></tr><tr><td>Screenshots</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\bizhawk\lynx</code></p></td></tr></tbody></table>

## Guides

### Multiplayer (ComLynx)

With **libretro: gearlynx**, **EMULATION > NUMBER OF PLAYERS (COMLYNX)** links 2, 3 or 4 consoles on the same screen, one controller per player. **VIDEO > SCREEN LAYOUT POSITIONING** chooses the layout (**GRID**, **LEFT TO RIGHT**, **TOP TO BOTTOM**). Games must support ComLynx (Checkered Flag, Slime World, Warbirds, Xybots…). With ComLynx, the core disables save states and achievements, and RetroBat removes the decorations.



### 75 Hz screen

The Lynx displays 75 frames per second. On a 60 Hz screen, scrolling may stutter: **VIDEO > FORCE 60HZ** (mednafen\_lynx) makes it smooth.

### Other useful options

<table><thead><tr><th width="204.5">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>mednafen_lynx, handy, gearlynx</td><td><strong>VIDEO > SCREEN ROTATION</strong></td><td>Forces the screen orientation.</td></tr><tr><td>handy</td><td><strong>VISUAL RENDERING > GHOSTING EFFECT</strong></td><td>Reproduces the blur of the original LCD screen.</td></tr><tr><td>Mednafen</td><td><strong>AUDIO > AUDIO FILTER</strong></td><td>Softens the harsh sound of some games.</td></tr><tr><td>Mednafen</td><td><strong>CONTROLS > ROTATE D-PAD</strong></td><td>Rotates the D-pad with the screen.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="336.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start, black screen</td><td><code>lynxboot.img</code> is missing from <code>bios</code>, or it does not have exactly this name. handy starts without it.</td></tr><tr><td>The game is sideways or the controls are the wrong way</td><td>Set <strong>VIDEO > SCREEN ROTATION</strong>, or press SELECT (handy).</td></tr><tr><td>No achievements or save states with gearlynx</td><td>ComLynx is enabled: set <strong>NUMBER OF PLAYERS (COMLYNX)</strong> back to default.</td></tr></tbody></table>
