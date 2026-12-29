---
description: Lexaloffle Games
---

# Pico-8

<div align="left"><figure><img src="../../../.gitbook/assets/image (916).png" alt="" width="373"><figcaption></figcaption></figure></div>

## Overview

**PICO-8** is a fantasy console created by Lexaloffle in 2015. It sets deliberate limits: a 128 × 128 pixel screen, 16 colors, two action buttons (**O** and **X**), 32 KB cartridges. The games, often very polished (Celeste was born on PICO-8), are written in Lua and shared for free by the community.

Cartridges are `.p8` files, or `.p8.png` pictures that show the game label and hold the game.

{% embed url="https://en.wikipedia.org/wiki/PICO-8" %}

{% embed url="https://www.lexaloffle.com/pico-8.php" %}

## At a glance

<table><thead><tr><th width="260.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\pico8</code></td></tr><tr><td><strong>Extensions</strong></td><td>.p8 .png .exe</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: retro8</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic (libretro cores); PICO-8 handles its controllers itself</td></tr><tr><td><strong>Save states</strong></td><td>libretro: fake08</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="159">Emulator</th><th width="152.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: retro8</strong> (default)</td><td>Simple games</td><td>Included with RetroBat.</td><td>Emulator still in development: part of the games do not work. No game saves, no save states, no pause menu. O and X buttons swapped compared to the other emulators.</td></tr><tr><td><strong>libretro: fake08</strong></td><td>Everyone</td><td>Included with RetroBat. Good compatibility, game saves and save states, pause menu.</td><td>A few recent games do not work.</td></tr><tr><td><strong>pico8</strong></td><td>PICO-8 owners</td><td>The real PICO-8: every game works, games exported as <code>.exe</code>.</td><td>Paid software, <strong>not included</strong> with RetroBat.</td></tr></tbody></table>

**Advice: choose libretro: fake08** for the system, and **pico8** if you bought PICO-8.

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="120.75">Format</th><th width="114.25">Emulators</th><th>Description</th></tr></thead><tbody><tr><td><strong>.p8</strong></td><td>All</td><td>Cartridge in text format.</td></tr><tr><td><strong>.p8.png</strong></td><td>All</td><td>Cartridge as a picture: the game label, with the game hidden inside. Do not convert it, keep the <code>.png</code> as is.</td></tr><tr><td><strong>.exe</strong></td><td>pico8</td><td>Game exported by PICO-8 for Windows.</td></tr></tbody></table>

Games can be found on the Lexaloffle website (**BBS** section) and on itch.io.

## Controls

RetroBat sets up the controller automatically for the libretro cores. PICO-8 reads the controllers itself.

<table><thead><tr><th width="161.5">RetroBat controller</th><th>libretro: fake08</th><th>pico8</th><th>libretro: retro8</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>O</td><td>O</td><td>X</td></tr><tr><td>EAST</td><td>X</td><td>X</td><td>O</td></tr><tr><td>START</td><td>Pause menu</td><td>Pause menu</td><td>—</td></tr><tr><td>NORTH</td><td>Mouse click (games that use the mouse)</td><td>—</td><td>—</td></tr></tbody></table>

With **pico8**, if a controller is not recognized, add its SDL mapping to `sdl_controllers.txt` (`emulators\pico8` folder).

### Hotkeys

<table><thead><tr><th width="166.5">Emulator</th><th>Hotkeys</th></tr></thead><tbody><tr><td>libretro cores</td><td>Standard RetroArch hotkeys (see the <a href="pico-8.md#hotkeys"><strong>Hotkeys</strong></a> page).</td></tr><tr><td>pico8</td><td><strong>HOTKEY + START</strong>: quit.</td></tr></tbody></table>

## Installing PICO-8 (pico8 emulator)

1. Buy PICO-8 on the Lexaloffle website and download the **Windows** version (`.zip`).
2. Copy the content of the `.zip` (`pico8.exe`, `pico8.dat`, `SDL2.dll`…) to `emulators\pico8`.
3. Choose the **pico8** emulator for the system or for a game.

## Useful options

With **pico8**, in the advanced system or game settings:

* **VIDEO > VIDEO MODE**, **FORCE FULLSCREEN**, **MONITOR INDEX**.

## Folders

| Content                                    | Folder                        |
| ------------------------------------------ | ----------------------------- |
| fake08: game saves                         | `saves\pico8\cdata`           |
| fake08: save states                        | `saves\pico8\libretro.fake08` |
| pico8: settings and game saves             | `emulators\pico8` (`cdata`)   |
| pico8: screenshots (F6) and GIFs (F8 / F9) | `screenshots\pico8`           |
| libretro cores: screenshots                | `screenshots`                 |

## Known issues

<table><thead><tr><th width="332.75">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>A game does not start or crashes with libretro: retro8</td><td>retro8 does not handle all of PICO-8: choose <strong>libretro: fake08</strong> (or <strong>pico8</strong>).</td></tr><tr><td>The O and X buttons are swapped</td><td>This happens with retro8: choose <strong>libretro: fake08</strong>.</td></tr><tr><td>Progress is not kept</td><td>retro8 does not keep game saves: choose <strong>libretro: fake08</strong> or <strong>pico8</strong>.</td></tr><tr><td>Immediate return to the list with pico8</td><td>PICO-8 is not installed: copy <code>pico8.exe</code> and its files to <code>emulators\pico8</code> (see <a href="pico-8.md#installing-pico-8-pico8-emulator">Installing PICO-8</a>).</td></tr><tr><td>An <code>.exe</code> game does not start</td><td>The libretro cores do not read <code>.exe</code> files: choose the <strong>pico8</strong> emulator for this game (PICO-8 must also be installed).</td></tr><tr><td>HOTKEY + START does not close an <code>.exe</code> game</td><td>Use the game pause menu, or <strong>ALT + F4</strong> on the keyboard.</td></tr></tbody></table>
