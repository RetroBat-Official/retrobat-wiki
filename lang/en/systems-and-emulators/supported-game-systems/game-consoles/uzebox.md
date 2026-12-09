# Uzebox

<div align="left"><figure><img src="../../../.gitbook/assets/uzebox.png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **Uzebox** (2008) is an open-source retro console designed by Alec Bourque around an Atmel AVR microcontroller. Everything is done in software, including picture and sound. It is played with Super Nintendo controllers; some games use the SNES mouse. The games, made by the community, are `.uze` files.

{% embed url="https://en.wikibooks.org/wiki/History_of_video_games/Platforms/UzeBox" %}

## At a glance

<table><thead><tr><th width="256.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\uzebox</code></td></tr><tr><td><strong>Extensions</strong></td><td>.uze</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: uzem</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: uzem, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: uzem, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="147.75">Emulator</th><th width="144">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: uzem</strong> (default)</td><td>Everyone</td><td>RetroAchievements, save states.</td><td>One player only.</td></tr><tr><td><strong>bizhawk: Uzem</strong></td><td>BizHawk users</td><td>Two players, save states in the RetroBat menu.</td><td>—</td></tr></tbody></table>

**When in doubt, keep libretro: uzem.**

## BIOS

No BIOS is needed.

## Which game format?

| Format   | Description  |
| -------- | ------------ |
| **.uze** | Uzebox game. |

Games can be downloaded from the Uzebox website ([**Games**](https://uzebox.org/wiki/index.php?title=Games_and_Demos) section).

## Controls

RetroBat sets up the controllers automatically. The controller is the Super Nintendo one, with the same button positions.

<table><thead><tr><th width="232.75">RetroBat controller</th><th>Uzebox (SNES controller)</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>NORTH</td><td>X</td></tr><tr><td>WEST</td><td>Y</td></tr><tr><td>L1 / R1</td><td>L / R</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. BizHawk uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="266.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>uzem core: save states</td><td><code>saves\uzebox\libretro.uzem</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\uzebox\bizhawk\sstates\Uzem</code></td></tr><tr><td>BizHawk: screenshots</td><td><code>screenshots\bizhawk\uzebox</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="256.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Player 2 does not respond</td><td>The libretro core handles one player only: use <strong>bizhawk: Uzem</strong>.</td></tr></tbody></table>
