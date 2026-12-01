---
description: xash3d_fwgs
---

# Half Life

<div align="left"><figure><img src="../../../.gitbook/assets/image (793).png" alt="" width="183"><figcaption></figcaption></figure></div>

## Overview

**Half-Life** (Valve, 1998) is a first-person shooter that marked the genre with its seamless storytelling. Its add-ons **Opposing Force** and **Blue Shift**, and many mods, use the same engine.

RetroBat uses **Xash3D FWGS**, an engine compatible with the Half-Life one (GoldSrc).

The game files are not provided: use the ones from your own copy (Steam).

{% embed url="https://github.com/FWGS/xash3d-fwgs" %}

## At a glance

<table><thead><tr><th width="236.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\halflife</code></td></tr><tr><td><strong>Extensions</strong></td><td>.game</td></tr><tr><td><strong>Default emulator</strong></td><td>xash3d</td></tr><tr><td><strong>BIOS</strong></td><td>None (game files to provide)</td></tr><tr><td><strong>Controller setup</strong></td><td>No: set in the game</td></tr><tr><td><strong>Save states</strong></td><td>No: in-game saves</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr><tr><td><strong>Light guns</strong></td><td>—</td></tr><tr><td><strong>Wheels</strong></td><td>—</td></tr><tr><td><strong>Optional BIOS</strong></td><td>—</td></tr></tbody></table>

## BIOS

No BIOS is needed. Copy the `valve` folder of your game (and `gearbox`, `bshift` for the add-ons) to `roms\halflife`.

## Which game format?

An empty `.game` file placed in `roms\halflife` starts a game. Its name must be the name of the game folder (`gearbox.game` for the `gearbox` folder), except for Half-Life: a name containing "half" and "life" (`half-life.game`) starts the game of the `valve` folder.

## Controls

RetroBat does not configure the controller: set it in the game options. The game can also be played with keyboard and mouse.

**CONTROLS > INVERT MOUSE**, **SHOW CROSSHAIR**, **AUTO AIM** and **MOUSE SENSITIVITY** can be set in RetroBat.

### Hotkeys

<table><thead><tr><th width="225.25">Hotkey</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quit</td></tr></tbody></table>

## Folders

<table><thead><tr><th width="270.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games and engine</td><td><code>roms\halflife</code></td></tr><tr><td>Saves and configuration</td><td><code>roms\halflife\&#x3C;game folder></code></td></tr></tbody></table>

## Guides

### Add a game

```
roms\halflife\
├── valve\          (Half-Life files)
├── gearbox\        (Opposing Force)
├── bshift\         (Blue Shift)
├── cstrike\
├── half-life.game
├── gearbox.game
└── bshift.game
```

{% hint style="info" %}
At each launch, RetroBat copies (or updates) the Xash3D engine files to `roms\halflife`: the engine must be in the games folder to work.
{% endhint %}

### Options

* **BILINEAR FILTERING** smooths the textures (enabled by default), **VERTICAL SYNC**.
* **AUDIO > DISABLE DSP** turns off the echo and reverb effects.

## Known issues

<table><thead><tr><th width="272.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The wrong game is started</td><td>The name of the <code>.game</code> file must be the name of the game folder.</td></tr></tbody></table>
