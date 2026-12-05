---
description: '2D Fighting Game Engine - Released: 1999'
---

# MUGEN

<div align="left"><figure><img src="../../../.gitbook/assets/image (6).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

**M.U.G.E.N** is a 2D fighting game engine created by **Elecbyte** in 1999. Free, it lets anyone create their own characters, stages, menu screens ("screenpacks") and music: the community has made tens of thousands of them, often inspired by Street Fighter, The King of Fighters or Marvel vs. Capcom.

MUGEN games come in a complete folder with the engine (`mugen.exe`), the characters and the stages. RetroBat starts this engine and sets up the game display.

{% embed url="https://en.wikipedia.org/wiki/Mugen_(game_engine)" %}

## At a glance

<table><thead><tr><th width="247.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\mugen</code></td></tr><tr><td><strong>Extensions</strong></td><td>.mugen .game .pc .win</td></tr><tr><td><strong>Default emulator</strong></td><td>mugen (engine provided with each game)</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Partial (controller enabled, buttons set in the game)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator?

<table><thead><tr><th width="204.5">Emulator</th><th width="329.75">Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>mugen</strong> (only emulator)</td><td>Starts the engine provided with the game, in fullscreen, with the game resolution and vertical sync set from RetroBat. Enables the controller.</td><td>Buttons are set in the game. No decorations.</td></tr></tbody></table>

Games made for **Ikemen GO** (with `Ikemen_GO.exe`) go in the [**IKEMEN**](ikemen.md) system (`roms\ikemen`).

## BIOS

No BIOS required.

## Which game format?

<table><thead><tr><th width="260.25">Format</th><th>Notes</th></tr></thead><tbody><tr><td><strong>Folder</strong> <code>.mugen</code> (or <code>.pc</code>, <code>.win</code>)</td><td>The game folder, renamed with the extension. RetroBat starts the executable (<code>.exe</code>) it contains.</td></tr><tr><td><strong>.game</strong></td><td>Small text file whose first line gives the path of the game executable: full path, or path relative to the file folder starting with <code>.\</code> (e.g. <code>.\My game\mugen.exe</code>). The next lines, optional, are passed as arguments.</td></tr></tbody></table>

```
roms\
└─ mugen\
   └─ My game.mugen\
      ├─ mugen.exe
      ├─ chars\
      ├─ data\
      │  └─ mugen.cfg
      ├─ sound\
      └─ stages\
```

If the folder holds several executables, RetroBat starts the first one (in alphabetical order, uninstallers excluded): use a `.game` file to pick the right one.

<div align="left"><figure><img src="../../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure></div>

## Controls

When a controller is plugged in, RetroBat enables the joystick of players 1 and 2 in `data\mugen.cfg` (`P1.Joystick.type` and `P2.Joystick.type` in the `[Input]` section, found in MUGEN 1.0 and 1.1). Buttons and controller order stay those of the game: change them in the game options (**Input Config**).

Usual MUGEN buttons with an Xbox-style controller (games can change them):

<table><thead><tr><th width="255.25">RetroBat controller</th><th>Game button</th></tr></thead><tbody><tr><td>D-pad</td><td>Move</td></tr><tr><td>SOUTH / EAST</td><td>A / B (kicks)</td></tr><tr><td>WEST / NORTH</td><td>X / Y (punches)</td></tr><tr><td>L1</td><td>Z</td></tr><tr><td>R1</td><td>C</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

### Hotkeys

<table><thead><tr><th width="198.25">Hotkey</th><th width="196.5">Action</th><th>Keyboard</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Exit</td><td>—</td></tr><tr><td>—</td><td>Screenshot (PNG)</td><td><code>F12</code></td></tr><tr><td>—</td><td>Fullscreen / window</td><td><code>Alt</code> + <code>Enter</code></td></tr></tbody></table>

Keys `F1` to `F5` are MUGEN debug keys (can be disabled with `AllowDebugKeys = 0` in `data\mugen.cfg`).

## Folders

<table><thead><tr><th width="315.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\mugen</code></td></tr><tr><td>Game settings (display, keys, options)</td><td><code>roms\mugen\&#x3C;game>\data\mugen.cfg</code></td></tr></tbody></table>

## Useful options

<table><thead><tr><th width="257.75">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>INTERNAL RESOLUTION</strong></td><td>Native resolution of the game (640x480, 960x720, 1280x720, 1280x960, 1920x1080 or <strong>SAME AS SCREEN</strong>). Without setting, the one set in the game.</td></tr><tr><td><strong>VIDEO > VIDEO MODE</strong></td><td>Changes the screen resolution during the game; it is also the size of the game window. Without setting, the current screen resolution.</td></tr><tr><td><strong>VERTICAL SYNC</strong></td><td>Avoids screen tearing (enabled by default).</td></tr><tr><td><strong>VIDEO > MONITOR INDEX</strong></td><td>Screen used for the game.</td></tr></tbody></table>

In `data\mugen.cfg`, RetroBat writes the screen resolution as the window size (`Width` / `Height`), and the **INTERNAL RESOLUTION**, when set, as the game resolution (`GameWidth` / `GameHeight`, MUGEN 1.0 and 1.1). Screenpacks are made for a given resolution (often 640x480 or 1280x720): changing it can shift the menus.

<div align="left"><figure><img src="../../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure></div>

## Known issues

<table><thead><tr><th width="284">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>RetroBat options have no effect</td><td>The game has no <code>data\mugen.cfg</code> file: RetroBat only changes this file.</td></tr><tr><td>The controller does not respond</td><td>Plug it in before starting the game. With an old MUGEN version (no <code>P1.Joystick.type</code> in <code>data\mugen.cfg</code>), enable it in the game options (<strong>Input Config</strong>).</td></tr><tr><td>Menus or stages badly framed, cut or stretched</td><td>The <strong>INTERNAL RESOLUTION</strong> does not match the screenpack: set it back to default (resolution set in the game) or pick the screenpack one (often 640x480 or 1280x720). With MUGEN 1.1, the <code>KeepAspect</code>, <code>StageFit</code> and <code>SystemFit</code> settings of the <code>[Video]</code> section of <code>data\mugen.cfg</code> also change the framing.</td></tr><tr><td>The wrong program starts</td><td>The folder holds several executables: create a <code>.game</code> file pointing to <code>mugen.exe</code>.</td></tr><tr><td>The game is slow</td><td>With MUGEN 1.1, set <code>RenderMode = OpenGL</code> in the <code>[Video]</code> section of <code>data\mugen.cfg</code>.</td></tr></tbody></table>
