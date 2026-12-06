---
description: OpenLara
---

# Tomb Raider

<div align="left"><figure><img src="../../../.gitbook/assets/image (828).png" alt=""><figcaption></figcaption></figure></div>

## Overview

**Tomb Raider** (Core Design, 1996) is the first game of the Lara Croft series, a 3D action-adventure game.

RetroBat runs it with the **OpenLara** libretro core, a free engine that recreates the original game in high resolution.

The game files are not provided: use the ones from your own copy (PC, PlayStation, Saturn, or Steam / GOG).

{% embed url="https://docs.libretro.com/library/openlara/" %}

## At a glance

<table><thead><tr><th width="246.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\openlara</code></td></tr><tr><td><strong>Extensions</strong></td><td>.croft</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: openlara</td></tr><tr><td><strong>BIOS</strong></td><td>None (game files to provide)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No: in-game saves</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr><tr><td><strong>Light guns</strong></td><td>—</td></tr><tr><td><strong>Wheels</strong></td><td>—</td></tr><tr><td><strong>Optional BIOS</strong></td><td>—</td></tr></tbody></table>

{% hint style="info" %}
Only Tomb Raider 1 can be played from start to finish with OpenLara.
{% endhint %}

## BIOS

No BIOS is needed.

## Which game format?

A `.croft` text file placed in `roms\openlara` gives the level to start. The core accepts `.phd` (PC), `.psx` (PlayStation), `.sat` (Saturn) and `.tr2` levels.

For example, this file starts the "gym" level (Lara's home) of Tomb Raider 1:

<div align="left"><figure><img src="../../../.gitbook/assets/image (829).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="info" %}
Once a level is started, the game menu lets you start a new game.
{% endhint %}

## Controls

### Automatic configuration

<table><thead><tr><th width="237.75">RetroBat controller</th><th>Action</th></tr></thead><tbody><tr><td>D-pad</td><td>Move</td></tr><tr><td>WEST</td><td>Jump</td></tr><tr><td>SOUTH</td><td>Action (shoot, grab)</td></tr><tr><td>EAST</td><td>Roll</td></tr><tr><td>NORTH</td><td>Draw weapon</td></tr><tr><td>L1</td><td>Look (hold)</td></tr><tr><td>R1</td><td>Walk (hold)</td></tr><tr><td>L2</td><td>Crouch (Tomb Raider 3 and later)</td></tr><tr><td>R2</td><td>Sprint (Tomb Raider 3 and later)</td></tr><tr><td>SELECT</td><td>Inventory</td></tr><tr><td>START</td><td>Menu</td></tr></tbody></table>

### Hotkeys

RetroArch hotkeys, without save states. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="287.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games and <code>.croft</code> files</td><td><code>roms\openlara</code></td></tr></tbody></table>

## Guides

### File layout

```
roms\openlara\
├── *.croft
└── Tomb Raider\
    ├── audio\
    │   ├── 1\   (XXX.ogg or track_XX.ogg)
    │   ├── 2\   (track_XX.ogg and MAIN.SFX)
    │   └── 3\   (track_XX.ogg and MAIN.SFX)
    ├── level\
    │   ├── 1\   (*.PNG and *.PHD, *.PSX or *.SAT)
    │   ├── 2\   (*.PNG and *.TR2 or *.PSX)
    │   └── 3\   (*.PNG and *.TR2 or *.PSX)
    └── video\
        ├── 1\   (*.RPL or *.FMV)
        ├── 2\   (*.RPL or *.FMV)
        └── 3\   (*.RPL or *.FMV)
```

### Options

**INTERNAL RESOLUTION** from 320x240 to 7680x4320, **VIDEO > FRAMERATE** from 30 to 244 frames per second.
