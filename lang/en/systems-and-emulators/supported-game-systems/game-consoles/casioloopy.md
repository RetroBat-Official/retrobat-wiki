---
description: Casio
---

# Casio Loopy

<div align="left"><figure><img src="../../../.gitbook/assets/image (859).png" alt="" width="300"><figcaption></figcaption></figure></div>

## Overview

The **Casio Loopy** (Casio, 1995) is a 32-bit console released only in Japan and aimed at girls. It has a built-in thermal printer that prints stickers from game pictures. About ten cartridges were released, along with the Magical Shop add-on that captures pictures from a video source.

{% embed url="https://en.wikipedia.org/wiki/Casio_Loopy" %}

## At a glance

<table><thead><tr><th width="244"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\loopy</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>casloopy.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="141.5">Emulator</th><th width="138.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>RetroArch menu.</td><td>No sound nor printer, no save states.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Same limitations.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="132.75">File</th><th width="153">Folder</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>casloopy.zip</code></td><td><code>bios</code></td><td><code>hd6437021.lsi302</code>, <code>hn62434fa.lsi352</code></td><td>Every emulator (required)</td></tr><tr><td><code>casloopy.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="155.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong></td><td>Compressed cartridge, or romset from the MAME <code>casloopy</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically.

<table><thead><tr><th width="220.25">RetroBat controller</th><th>Casio Loopy</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>WEST</td><td>A</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>EAST</td><td>C</td></tr><tr><td>NORTH</td><td>D</td></tr><tr><td>L1 / R1</td><td>L / R</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Known issues

<table><thead><tr><th width="229">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>No sound</td><td>The console sound is not emulated by MAME yet.</td></tr><tr><td>The game does not start</td><td><code>casloopy.zip</code> is missing in <code>bios</code>, or it does not match the MAME version.</td></tr></tbody></table>
