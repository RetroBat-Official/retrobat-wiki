---
description: Aduros
---

# WASM-4

<div align="left"><figure><img src="../../../.gitbook/assets/wasm4.png" alt=""><figcaption></figcaption></figure></div>

## Overview

**WASM-4** is a free and open source fantasy console, created by Bruno Garcia (Aduros) in 2021. Its limits are very strict: a 160 × 160 pixel screen, 4 colors, two-button gamepads (**X** and **Z**), 1 KB to save. The games are **WebAssembly** programs (`.wasm`), written in many languages (C, Rust, Zig, Go…), often during game jams.

{% embed url="https://wasm4.org/" %}

## At a glance

<table><thead><tr><th width="237.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\wasm4</code></td></tr><tr><td><strong>Extensions</strong></td><td>.wasm .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: wasm4</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>libretro: wasm4</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: wasm4</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: wasm4</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="152.25">Emulator</th><th width="107.75">For whom?</th><th width="306.5">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: wasm4</strong> (default)</td><td>Everyone</td><td>Up to 4 players, RetroAchievements, netplay, save states.</td><td>—</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="147.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.wasm</strong></td><td>The WASM-4 game.</td></tr><tr><td><strong>.zip</strong></td><td>The compressed game.</td></tr></tbody></table>

Games can be found on the WASM-4 website ([**Play**](https://wasm4.org/play) section).

## Controls

RetroBat sets up the controllers automatically (up to 4 players). The WASM-4 gamepad has a D-pad and two buttons, X and Z.

<table><thead><tr><th width="254">RetroBat controller</th><th>WASM-4</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST or NORTH</td><td>X</td></tr><tr><td>SOUTH or WEST</td><td>Z</td></tr></tbody></table>

Games that use the mouse are played with the computer mouse.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="185.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Game saves</td><td><code>saves\wasm4</code></td></tr><tr><td>Save states</td><td><code>saves\wasm4\libretro.wasm4</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>
