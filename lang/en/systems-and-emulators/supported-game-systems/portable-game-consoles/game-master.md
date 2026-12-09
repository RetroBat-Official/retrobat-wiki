---
description: Hartung
---

# Game Master

<div align="left"><figure><img src="../../../.gitbook/assets/image (879).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Game Master** (Hartung, 1990) is a handheld made in Hong Kong and sold mainly in Europe under several names: Systema 2000 in the UK, Videojet Game Master in France, Prodis PDJ-10 in Spain, Game Tronic, Super Game… Cheap, it was meant as an alternative to the Game Boy. Its monochrome LCD screen shows 61 × 64 pixels. It has a D-pad, two buttons (A and B), Select and Start, and about twenty cartridge games.

{% embed url="https://en.wikipedia.org/wiki/Game_Master_(console)" %}

## At a glance

<table><thead><tr><th width="222.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\gmaster</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gmaster.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="147.75">Emulator</th><th width="125.5">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>Save states, netplay.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="129">File</th><th width="152.5">Folder</th><th width="333.5">Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>gmaster.zip</code></td><td><code>bios</code></td><td><code>d78c11agf_e19.u1</code> (6bff08b5e5f96de405cd56d5f04a08f8)</td><td>Every emulator (required)</td></tr><tr><td><code>gmaster.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list (shipped with RetroBat)</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="174">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>gmaster</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically.

<table><thead><tr><th width="235.25">RetroBat controller</th><th>Game Master</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>A</td></tr><tr><td>EAST</td><td>B</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="270.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro: mame: save states</td><td><code>saves\gmaster\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="251.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>gmaster.zip</code> is missing from <code>bios</code>, or it does not match the MAME version.</td></tr><tr><td>The screen flickers at times</td><td>Real hardware flaw, reproduced by MAME (very visible in Finite Zone).</td></tr></tbody></table>
