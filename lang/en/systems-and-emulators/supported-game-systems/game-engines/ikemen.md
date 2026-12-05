---
description: M.U.G.E.N compatible 2D fighting game engine
---

# IKEMEN

<div align="left"><figure><img src="../../../.gitbook/assets/image (798).png" alt=""><figcaption></figcaption></figure></div>

## Overview

**Ikemen GO** is a free 2D fighting game engine, compatible with the characters, stages and screens of **M.U.G.E.N** (the famous engine created by Elecbyte in 1999). It is a rewrite, in the Go language, of an older engine simply called **Ikemen** (2016). It adds many features: high resolution, online play, training mode, Lua scripts…

The community makes complete games with Ikemen GO (characters, stages, menus): each game comes in a folder with its own `Ikemen_GO.exe` executable. RetroBat starts this executable and sets up the game display.

{% embed url="https://ikemen-engine.github.io/" %}

## At a glance

<table><thead><tr><th width="256.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\ikemen</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ikemen .game .pc .win</td></tr><tr><td><strong>Default emulator</strong></td><td>ikemen (engine provided with each game)</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>No (game settings)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No (online play built into Ikemen GO, not managed by RetroBat)</td></tr></tbody></table>

## Which emulator?

<table><thead><tr><th width="140.75">Emulator</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>ikemen</strong> (only emulator)</td><td>Starts the engine provided with the game. Fullscreen, game resolution, vertical sync, anti-aliasing and video driver set from RetroBat. Decorations.</td><td>Controllers are set in the game. RetroBat options only apply after the first launch (see <a href="ikemen.md#known-issues"><strong>Known issues</strong></a>).</td></tr></tbody></table>

Games made for **M.U.G.E.N** (with `mugen.exe`) go in the [**MUGEN**](mugen.md) system (`roms\mugen`).

## BIOS

No BIOS required.

## Which game format?

<table><thead><tr><th width="252.75">Format</th><th>Notes</th></tr></thead><tbody><tr><td><strong>Folder</strong> <code>.ikemen</code> (or <code>.pc</code>, <code>.win</code>)</td><td>The game folder, renamed with the extension. RetroBat starts the executable (<code>.exe</code>) it contains.</td></tr><tr><td><strong>.game</strong></td><td>Small text file whose first line gives the path of the game executable: full path, or path relative to the file folder starting with <code>.\</code> (e.g. <code>.\My game\Ikemen_GO.exe</code>). The next lines, optional, are passed as arguments.</td></tr></tbody></table>

```
roms\
└─ ikemen\
   └─ My game.ikemen\
      ├─ Ikemen_GO.exe
      ├─ chars\
      ├─ data\
      ├─ save\
      │  └─ config.ini
      └─ stages\
```

If the folder holds several executables, RetroBat starts the first one (in alphabetical order, uninstallers excluded): use a `.game` file to pick the right one.

<div align="left"><figure><img src="../../../.gitbook/assets/image (799).png" alt=""><figcaption></figcaption></figure></div>

## Controls

RetroBat does not configure controllers: Ikemen GO uses the game settings (`save\config.ini` file), which can be changed in the game (**Options > Input Settings > Joystick Config** in the default menu; the name changes with the game). Player 1 uses the first controller detected by the game, player 2 the second one: this order can differ from the RetroBat one.

Ikemen GO default buttons (games can change them):

<table><thead><tr><th width="264">RetroBat controller</th><th>Game button</th></tr></thead><tbody><tr><td>D-pad</td><td>Move</td></tr><tr><td>SOUTH / EAST</td><td>A / B (kicks)</td></tr><tr><td>WEST / NORTH</td><td>X / Y (punches)</td></tr><tr><td>R2 / R1</td><td>C / Z</td></tr><tr><td>L1 / L2</td><td>D / W</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Menu</td></tr></tbody></table>

On the keyboard (player 1): arrows, `Z` `X` `C` (A, B, C), `A` `S` `D` (X, Y, Z), `Q` `W` (D, W), `Enter` (Start).

### Hotkeys

<table><thead><tr><th width="192">Hotkey</th><th width="226.75">Action</th><th>Keyboard</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Exit</td><td>—</td></tr><tr><td>—</td><td>Pause</td><td><code>Esc</code></td></tr><tr><td>—</td><td>Screenshot</td><td><code>F12</code></td></tr><tr><td>—</td><td>Fullscreen / window</td><td><code>Alt</code> + <code>Enter</code></td></tr></tbody></table>

## Folders

<table><thead><tr><th width="315.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\ikemen</code></td></tr><tr><td>Game settings (display, keys, options)</td><td><p><code>roms\ikemen\&#x3C;game>\save\config.ini</code></p><p>(<code>config.json</code> for older versions)</p></td></tr><tr><td>Game saves (statistics, scores)</td><td><code>roms\ikemen\&#x3C;game>\save</code></td></tr><tr><td>Screenshots (<code>F12</code>)</td><td>game folder (<code>ScreenshotFolder</code> setting of <code>config.ini</code>)</td></tr></tbody></table>

## Useful options

RetroBat changes the settings already present in the game configuration file: an option that the game's Ikemen GO version does not have has no effect.

<table><thead><tr><th width="312.75">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>INTERNAL RESOLUTION</strong></td><td>Native resolution of the game (from 320x240 to 1920x1080, or <strong>SAME AS SCREEN</strong>). Without setting, the one chosen by the game.</td></tr><tr><td><strong>VERTICAL SYNC</strong></td><td>Avoids screen tearing (enabled by default).</td></tr><tr><td><strong>VISUAL RENDERING > ANTI-ALIASING (MSAA)</strong></td><td>Smooths edges: <strong>2X</strong> to <strong>32X</strong> (disabled by default). Higher values need a more powerful graphics card.</td></tr><tr><td><strong>DRIVERS > VIDEO</strong></td><td><strong>OPENGL</strong> (default) or <strong>VULKAN</strong>. Only for recent Ikemen GO versions. Vulkan is experimental.</td></tr><tr><td><strong>VIDEO > MONITOR INDEX</strong></td><td>Screen used for the game.</td></tr><tr><td><strong>DECORATIONS</strong></td><td>Frame around the picture (see the Decorations page).</td></tr></tbody></table>

The game starts in borderless fullscreen; **PREFER EXCLUSIVE FULLSCREEN** switches it to exclusive fullscreen, except when a decoration is displayed by the window over the game (when ReShade is not used).

## Known issues

<table><thead><tr><th width="346.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The first launch is windowed</td><td>The game creates its <code>save\config.ini</code> file on the first launch: RetroBat applies its settings from the next launch. Exit and start the game again.</td></tr><tr><td><strong>DRIVERS > VIDEO</strong> has no effect</td><td>The game uses an older Ikemen GO version, without the driver choice.</td></tr><tr><td>The wrong program starts</td><td>The folder holds several executables: create a <code>.game</code> file pointing to <code>Ikemen_GO.exe</code>.</td></tr><tr><td>Controllers are swapped or a button does not respond</td><td>Set the controllers in the game options (<strong>Joystick Config</strong>).</td></tr><tr><td>Black screen or crash with VULKAN</td><td>Set <strong>DRIVERS > VIDEO</strong> back to <strong>OPENGL</strong>.</td></tr></tbody></table>
