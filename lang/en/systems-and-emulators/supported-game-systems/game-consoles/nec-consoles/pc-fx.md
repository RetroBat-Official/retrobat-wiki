---
description: NEC
---

# PC-FX

<div align="left"><figure><img src="../../../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **PC-FX** is NEC's 32-bit console, successor of the PC Engine, released in Japan only in December 1994. Shaped like a PC tower and fitted with a CD drive, it focuses on high-quality full-motion video rather than 3D, just as the PlayStation and the Saturn were coming out.

Its library has 62 games, all in Japanese: mostly adventure and strategy games based on anime, visual novels and a few action games, such as **Battle Heat**, **Kishin Dōji Zenki FX: Vajra Fight**, **Chip-chan Kick!**, **Team Innocent** and **Der Langrisser FX**. Production ended in 1998.

Its pad is based on the 6-button PC Engine pad, with two **MODE** switches with two positions (A and B) that change what the buttons do in some games.

{% embed url="https://en.wikipedia.org/wiki/PC-FX" %}

## At a glance

<table><thead><tr><th width="246.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\pcfx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.cue .ccd .m3u .toc .chd</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mednafen_pcfx</td></tr><tr><td><strong>BIOS</strong></td><td><code>pcfx.rom</code> required</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro core, BizHawk; Mednafen with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro core, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro core</td></tr><tr><td><strong>Optional BIOS</strong></td><td><code>fx-scsi.rom</code> (not needed to play)</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="161">Emulator</th><th width="154">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: mednafen_pcfx</strong> (default)</td><td>Everyone</td><td>Beetle PC-FX, the libretro version of Mednafen's PC-FX emulation: mouse, RetroAchievements, netplay.</td><td>—</td></tr><tr><td><strong>mednafen</strong> (standalone)</td><td>Mednafen users</td><td>Same emulation, with the choice of the MODE switch positions and the (experimental) multitap.</td><td>No <code>.chd</code>. No RetroAchievements. Save states with hotkeys.</td></tr><tr><td><strong>bizhawk: PCFX</strong></td><td>BizHawk users</td><td>Mednafen emulation in BizHawk, RetroAchievements, save states in the RetroBat menu.</td><td>No <code>.chd</code>.</td></tr></tbody></table>

**If in doubt, keep libretro: mednafen\_pcfx.**

## BIOS

Put the BIOS in `bios`.

<table><thead><tr><th width="134.5">File</th><th>Description</th><th>Used by</th></tr></thead><tbody><tr><td><code>pcfx.rom</code></td><td>PC-FX BIOS, version 1.00. <strong>Required</strong>, checked by RetroBat (md5 <code>08e36edbea28a017f79f8d4f7ff9b6d7</code>).</td><td>All emulators</td></tr><tr><td><code>fx-scsi.rom</code></td><td>FX-SCSI controller ROM. Not needed to play (for developers only in Mednafen); checked by RetroBat as optional.</td><td>—</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="165.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.chd</strong></td><td>A single compressed file: the recommended format. Not with standalone Mednafen or BizHawk.</td></tr><tr><td><strong>.cue</strong> + <strong>.bin</strong></td><td>Disc image with its tracks. Read by all emulators. Launch the <code>.cue</code>.</td></tr><tr><td><strong>.ccd</strong> + <strong>.img</strong></td><td>CloneCD image.</td></tr><tr><td><strong>.toc</strong></td><td>cdrdao image.</td></tr><tr><td><strong>.m3u</strong></td><td>List of the discs of a multi-disc game.</td></tr></tbody></table>

## Controls

RetroBat automatically configures controllers for all emulators, up to 2 players.

<table><thead><tr><th width="206.5">RetroBat controller</th><th>PC-FX</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST</td><td>I</td></tr><tr><td>SOUTH</td><td>II</td></tr><tr><td>NORTH</td><td>III</td></tr><tr><td>WEST</td><td>IV</td></tr><tr><td>L1</td><td>V</td></tr><tr><td>R1</td><td>VI</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>RUN</td></tr><tr><td>L2 / R2</td><td>MODE 1 / MODE 2 switches (libretro core, Mednafen)</td></tr><tr><td>Right stick</td><td>MODE switches (BizHawk): left / right = MODE 1 to A / B, up / down = MODE 2 to A / B</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (3).png" alt="" width="338"><figcaption></figcaption></figure></div>

With the libretro core, **CONTROLS > PLAYER 1 CONTROLLER TYPE** (or **PLAYER 2**) **> MOUSE** connects the PC-FX mouse, used by a few games.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

Mednafen and BizHawk use the RetroBat hotkeys:

<table><thead><tr><th width="203.5">Action</th><th width="214.5">Controller</th><th>Keyboard</th></tr></thead><tbody><tr><td>Exit</td><td>HOTKEY + START</td><td><code>Esc</code></td></tr><tr><td>Pause</td><td>HOTKEY + SOUTH</td><td><code>P</code></td></tr><tr><td>Save state</td><td>HOTKEY + WEST</td><td><code>F2</code></td></tr><tr><td>Load state</td><td>HOTKEY + NORTH</td><td><code>F4</code></td></tr><tr><td>Previous / next slot</td><td>HOTKEY + Down / Up</td><td><code>F6</code> / <code>F7</code></td></tr><tr><td>Rewind (if enabled)</td><td>HOTKEY + Left</td><td><code>Backspace</code></td></tr><tr><td>Fast forward (hold)</td><td>HOTKEY + Right</td><td><code>L</code></td></tr><tr><td>Screenshot</td><td>HOTKEY + R3</td><td><code>F8</code></td></tr><tr><td>Fullscreen</td><td>HOTKEY + L3</td><td><code>F</code></td></tr></tbody></table>

Mednafen has two more hotkeys for multi-disc games: HOTKEY + L1 (`F11`) ejects or inserts the disc, HOTKEY + R2 (`F10`) selects the next disc.

## Folders

<table><thead><tr><th width="314">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro core, Mednafen: game saves</td><td><code>saves\pcfx</code></td></tr><tr><td>libretro core: save states</td><td><code>saves\pcfx\libretro.mednafen_pcfx</code></td></tr><tr><td>Mednafen: save states</td><td><code>saves\pcfx\mednafen\sstates</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\pcfx\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\pcfx\bizhawk\sstates\PCFX</code></td></tr><tr><td>Cheat codes</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\bizhawk\pcfx</code> (BizHawk)</p></td></tr><tr><td>Screenshots</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\bizhawk\pcfx</code></p></td></tr></tbody></table>

## Guides

### MODE switches

The PC-FX pad has two switches, **MODE 1** and **MODE 2**, each in position A or B. A few games use them to change what the buttons do.

* libretro core: L2 toggles MODE 1, R2 toggles MODE 2.
* Mednafen: L2 and R2 toggle the switches; **CONTROLS > MODE 1 VALUE** and **MODE 2 VALUE** set their position at startup (A by default).
* BizHawk: right stick (see [**Controls**](pc-fx.md#controls)).

### Other useful options

<table><thead><tr><th width="120.75">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>libretro core</td><td><strong>VIDEO > NO SPRITE LIMIT</strong></td><td>Removes flickering when many objects are on screen.</td></tr><tr><td>Mednafen</td><td><strong>EMULATION > CPU EMULATION MODE</strong></td><td><strong>FAST</strong> or <strong>ACCURATE</strong>. By default, Mednafen picks it by itself.</td></tr><tr><td>Mednafen</td><td><strong>CONTROLS > USE MULTITAP</strong></td><td>Experimental multitap (never released): <strong>PORT 1</strong>, <strong>PORT 2</strong> or <strong>BOTH PORTS</strong>.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="294">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>pcfx.rom</code> is missing from <code>bios</code>.</td></tr><tr><td>A <code>.chd</code> does not launch</td><td>Standalone Mednafen and BizHawk do not read <code>.chd</code>: use the libretro core or the <code>.cue</code> + <code>.bin</code>.</td></tr><tr><td>Buttons do not do what they usually do</td><td>A MODE switch has changed position: see <a href="pc-fx.md#mode-switches"><strong>MODE switches</strong></a>.</td></tr></tbody></table>
