---
description: Funtech
---

# Super A'Can

<div align="left"><figure><img src="../../../.gitbook/assets/image (5).png" alt="" width="343"><figcaption></figcaption></figure></div>

## Overview

The **Super A'Can** is a 16-bit console from the Taiwanese company Funtech Entertainment, released in Taiwan in 1995. It uses a Motorola 68000 processor, like the Mega Drive, with a sound chip driven by a 6502. Too expensive against the Super Nintendo and the Mega Drive, it was a failure: production stopped after one year.

Twelve games were released, almost all developed in Taiwan: Sango Fighter, Super Dragon Force, Speedy Dragon, Formosa Duel, Gambling Lord, Super Taiwanese Baseball League, The Son of Evil…

{% embed url="https://en.wikipedia.org/wiki/Super_A'Can" %}

## At a glance

<table><thead><tr><th width="244"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\supracan</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .can .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: v_bear</td></tr><tr><td><strong>BIOS</strong></td><td><code>supracan.zip</code> and <code>umc6650.zip</code> required</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>mame core</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="149">Emulator</th><th width="130.5">For whom?</th><th width="212.75">Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: v_bear</strong> (default)</td><td>Everyone</td><td>Emulator dedicated to the Super A'Can: all 12 games start, rewind.</td><td>Graphical glitches in Gambling Lord, Journey to the Laugh and Sango Fighter; Super Dragon Force can freeze during fights. No netplay.</td></tr><tr><td><strong>libretro: mame</strong></td><td>MAME users</td><td>MAME emulation, netplay.</td><td>Incomplete emulation (imperfect sound and graphics); 4 games do not work (Formosa Duel, Speedy Dragon, Super Taiwanese Baseball League, Rebel Star). Does not read <code>.can</code> files.</td></tr><tr><td><strong>mame64</strong></td><td>MAME users</td><td>Standalone MAME.</td><td>Same limits as the mame core.</td></tr></tbody></table>

**If in doubt, keep libretro: v\_bear.**

## BIOS

All three emulators need the internal programs of the console, in MAME format:

<table><thead><tr><th width="145.75">File</th><th>Content (CRC32)</th><th>Folder</th></tr></thead><tbody><tr><td><code>supracan.zip</code></td><td><code>internal_68k.bin</code> (8d575662), <code>internal_6502_1.bin</code> (fc9fb05f), <code>internal_6502_2.bin</code> (bf950ab7)</td><td><code>bios</code></td></tr><tr><td><code>umc6650.zip</code></td><td><code>umc6650.bin</code> (0ba78597)</td><td><code>bios</code></td></tr><tr><td><code>supracan.xml</code></td><td>MAME game list (softlist)</td><td><code>bios\mame\hash</code></td></tr></tbody></table>

These files are checked by RetroBat. V-Bear recognizes the BIOS files by their content, whatever their name: it also reads them uncompressed, in `bios\supracan`, `bios\superacan` or `bios`. `supracan.xml` is only used by MAME (**FORCE SOFTLIST** option).

## Which game format?

<table><thead><tr><th width="150.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image (MAME list dump).</td></tr><tr><td><strong>.can</strong></td><td>Cartridge image, V-Bear only.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game. Super Dragon Force comes in two files: keep them together in the <code>.zip</code>.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. The Super A'Can controller has the same layout as an Xbox controller:

<table><thead><tr><th width="287.75">RetroBat controller</th><th>Super A'Can</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>A</td></tr><tr><td>EAST</td><td>B</td></tr><tr><td>WEST</td><td>X</td></tr><tr><td>NORTH</td><td>Y</td></tr><tr><td>L1</td><td>L</td></tr><tr><td>R1</td><td>R</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>START</td></tr></tbody></table>

### Hotkeys

libretro cores use the standard RetroArch hotkeys (see the [**Hotkeys**](../../../navigation/hotkeys.md) page). MAME uses the ones described on the [**MAME**](../arcade/mame.md) page.

## Folders

<table><thead><tr><th width="294">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores: game saves</td><td><code>saves\supracan</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\supracan\libretro.&#x3C;core></code></p><p>(e.g. <code>saves\supracan\libretro.v_bear</code>)</p></td></tr><tr><td>MAME: game saves</td><td><code>saves\mame\nvram</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr></tbody></table>

## Guides

### Options

<table><thead><tr><th width="190.75">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>v_bear core</td><td><strong>EMULATION > REWIND</strong></td><td>Go back in the game.</td></tr><tr><td>mame core, mame64</td><td><strong>EMULATION > FORCE SOFTLIST</strong></td><td><strong>Super A'Can cartridges</strong>: MAME recognizes the game in its list (<code>bios\mame\hash\supracan.xml</code>).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="410.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td>Check that <code>supracan.zip</code> and <code>umc6650.zip</code> are in <code>bios</code>.</td></tr><tr><td>A <code>.can</code> file does not start with MAME</td><td>Only V-Bear reads <code>.can</code> files.</td></tr><tr><td>Formosa Duel, Speedy Dragon, Super Taiwanese Baseball League or Rebel Star does not work with MAME</td><td>Use V-Bear.</td></tr><tr><td>Super Dragon Force freezes</td><td>Known V-Bear issue: save often (save state).</td></tr></tbody></table>
