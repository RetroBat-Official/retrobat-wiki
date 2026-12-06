# OpenGOAL

<div align="left"><figure><img src="../../../.gitbook/assets/image (822).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

**Jak and Daxter** (Naughty Dog, PlayStation 2) is a platform and action game series: **Jak and Daxter: The Precursor Legacy** (2001), **Jak II** (2003) and **Jak 3** (2004).

**OpenGOAL** is a PC port of the games, rebuilt from the original code (written in the GOAL language): high resolution, widescreen, 60 frames per second.

The games are not provided: you need the `.iso` image of your own PlayStation 2 disc.

{% embed url="https://opengoal.dev/" %}

## At a glance

<table><thead><tr><th width="269"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\opengoal</code></td></tr><tr><td><strong>Extensions</strong></td><td>.opengoal</td></tr><tr><td><strong>Default emulator</strong></td><td>opengoal</td></tr><tr><td><strong>BIOS</strong></td><td>None (game <code>.iso</code> image to provide)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic (player 1 controller)</td></tr><tr><td><strong>Save states</strong></td><td>No: in-game saves</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr><tr><td><strong>Light guns</strong></td><td>—</td></tr><tr><td><strong>Wheels</strong></td><td>—</td></tr><tr><td><strong>Optional BIOS</strong></td><td>—</td></tr></tbody></table>

## BIOS

No BIOS is needed. You need the `.iso` image of the game, converted once by the OpenGOAL extractor (see [**Guides**](opengoal.md#extract-a-game)).

## Which game format?

A `.opengoal` text file placed in `roms\opengoal` gives the game to start:

* `jak1` for Jak and Daxter: The Precursor Legacy;
* `jak2` for Jak II;
* `jak3` for Jak 3.

<div align="left"><figure><img src="../../../.gitbook/assets/image (824).png" alt=""><figcaption></figcaption></figure></div>

## Controls

### Automatic configuration

RetroBat gives the player 1 controller to the game (the games are single player) and hides the other devices. The controls are those of a PlayStation 2 controller, buttons at the same place.

### Hotkeys

<table><thead><tr><th width="285.25">Hotkey</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quit</td></tr></tbody></table>

## Folders

<table><thead><tr><th width="265.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Launch files</td><td><code>roms\opengoal</code></td></tr><tr><td>Extracted games</td><td><code>emulators\opengoal\data</code></td></tr><tr><td>Configuration and saves</td><td><code>emulators\opengoal\config</code></td></tr></tbody></table>

## Guides

### Install the emulator

1. Download the latest Windows version (`opengoal-windows-vX.X.X.zip`):

{% embed url="https://github.com/open-goal/jak-project/releases" %}

2. Extract it to `emulators\opengoal`:

<div align="left"><figure><img src="../../../.gitbook/assets/image (823).png" alt=""><figcaption></figcaption></figure></div>

### Extract a game

**With RetroBat (recommended)**: in the advanced settings of the game, **EMULATION > JAK1 ISO PATH** (or JAK2, JAK3) gives the `.iso` image. On first launch, RetroBat runs the extractor; extraction takes several minutes, then the game starts. The image is not used afterwards.

**Manually**:

* create a `jakExtract.txt` text file in the folder of `extractor.exe`;
* write:

```
start extractor -g GAME "PATH-TO-THE-ISO"
```

replacing `GAME` with `jak1`, `jak2` or `jak3`, and the path with the one of your image, for example:

```
start extractor -g jak2 "C:\RetroBat\roms\ps2\Jak2.iso"
```

* change the extension to `.bat` and run the file.

### Options

* **EMULATION > GAME LANGUAGE**, **SUBTITLE LANGUAGE**, **USER INTERFACE > INTERFACE LANGUAGE**: a language the game does not have is ignored.
* **EMULATION > FORCE GAME REGION**, **GAME ASPECT RATIO** (including 4:3 and 16:9 PS2).

## Known issues

<table><thead><tr><th width="301.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>"… is not extracted yet"</td><td>Set the image in <strong>JAK1 ISO PATH</strong> (or JAK2, JAK3), or extract the game manually.</td></tr><tr><td>"extraction of … failed"</td><td>The image is not a recognized release of the game.</td></tr><tr><td>"Game not supported by engine"</td><td>The <code>.opengoal</code> file must hold <code>jak1</code>, <code>jak2</code> or <code>jak3</code>.</td></tr></tbody></table>
