---
description: NEC
---

# SuperGrafx

<div align="left"><figure><img src="../../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **SuperGrafx** is an enhanced version of the PC Engine, released by NEC in Japan in December 1989. It has a second graphics chip and more memory, for games closer to the arcade. It also plays all PC Engine HuCards and CDs.

For lack of games, it was a commercial failure: only five games are exclusive to it, **Battle Ace**, **Daimakaimura** (Ghouls 'n Ghosts), **Aldynes**, **Madō Ō Granzort** and **1941: Counter Attack**. **Darius Plus** and **Darius Alpha** run on both consoles, with less flickering on the SuperGrafx.

{% embed url="https://en.wikipedia.org/wiki/PC_Engine_SuperGrafx" %}

## At a glance

<table><thead><tr><th width="242.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\supergrafx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.pce .sgx .zip .7z .fba</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mednafen_supergrafx</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, BizHawk; Mednafen, Mesen and ares with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>mednafen_supergrafx and geargrafx cores, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                                           | For whom?       | Strengths                                                                                                                       | Limits                                                                            |
| -------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **libretro: mednafen\_supergrafx** (default)       | Everyone        | Beetle SuperGrafx, Mednafen's fast emulation with the SuperGrafx: 6-button pad, mouse, multitap, RetroAchievements, netplay.    | —                                                                                 |
| **libretro: geargrafx**                            | Curious users   | Recent and accurate emulator: console model choice, Avenue Pad 3 and 6 controllers, color palettes.                             | —                                                                                 |
| **libretro: fbneo**                                | FBNeo users     | Same settings as FBNeo's arcade games.                                                                                          | Only `.zip` or `.7z` archives named like FBNeo's SuperGrafx sets.                 |
| **mednafen** (standalone)                          | Mednafen users  | Mednafen's complete emulation.                                                                                                  | No RetroAchievements. Save states with hotkeys.                                   |
| **mesen**                                          | Mesen users     | Mesen 2: accurate emulation and debugging tools.                                                                                | No RetroAchievements. Save states with hotkeys.                                   |
| **ares**                                           | Purists         | Very accurate emulation.                                                                                                        | Single player only. No RetroAchievements. Save states with hotkeys.               |
| **bizhawk: HyperNyma**, **PCEHawk**, **TurboNyma** | BizHawk users   | Mednafen emulation (HyperNyma, TurboNyma) or BizHawk's own core (PCEHawk). RetroAchievements, save states in the RetroBat menu. | —                                                                                 |
| **magicengine**                                    | Nostalgic users | Historical PC Engine emulator, high-resolution rendering and scanlines.                                                         | No RetroAchievements. Save states not managed by RetroBat. A single hotkey: exit. |

**If in doubt, keep libretro: mednafen\_supergrafx.**

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="182.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.sgx</strong>, <strong>.pce</strong></td><td>SuperGrafx HuCard image. Read by all emulators except FBNeo. <code>.pce</code> games are recognized from their content.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game (one game per archive).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong> (FBNeo)</td><td>FBNeo only reads archives named after its SuperGrafx sets (see FBNeo's game list).</td></tr></tbody></table>

Put the other PC Engine games in `roms\pcengine`: the SuperGrafx plays them, but they have their own system.

## Controls

RetroBat automatically configures controllers for all emulators. The SuperGrafx uses the PC Engine pad: a D-pad, two buttons **I** and **II**, **SELECT** and **RUN**.

<table><thead><tr><th width="212.75">RetroBat controller</th><th>SuperGrafx</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST</td><td>I</td></tr><tr><td>SOUTH</td><td>II</td></tr><tr><td>WEST</td><td>III (6-button pad)</td></tr><tr><td>NORTH</td><td>IV (6-button pad)</td></tr><tr><td>L1</td><td>V (6-button pad)</td></tr><tr><td>R1</td><td>VI (6-button pad)</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>RUN</td></tr><tr><td>L2</td><td>2 / 6-button switch (mednafen_supergrafx core, Mednafen); 2-button pad (BizHawk); turbo II on / off (geargrafx core)</td></tr><tr><td>R2</td><td>6-button pad (BizHawk); turbo I on / off (geargrafx core)</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (1).png" alt="" width="338"><figcaption></figcaption></figure></div>

The 6-button pad is enabled with **CONTROLS > USE 6-BUTTON PAD** (mednafen\_supergrafx core and ares), **CONTROLS > CONTROLLER TYPE > AVENUE PAD 6** (geargrafx core) or **CONTROLS > PLAYER 1 CONTROLLER TYPE > 6-BUTTON CONTROLLER** (Mesen). To play with more people, the multitap is plugged in as on the PC Engine: see the [**PC Engine**](pc-engine-turbografx-16.md) page.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

Mednafen, Mesen, ares and BizHawk use the RetroBat hotkeys:

| Action               | Controller         | Keyboard    |
| -------------------- | ------------------ | ----------- |
| Exit                 | HOTKEY + START     | `Esc`       |
| Pause                | HOTKEY + SOUTH     | `P`         |
| Save state           | HOTKEY + WEST      | `F2`        |
| Load state           | HOTKEY + NORTH     | `F4`        |
| Previous / next slot | HOTKEY + Down / Up | `F6` / `F7` |
| Rewind (if enabled)  | HOTKEY + Left      | `Backspace` |
| Fast forward (hold)  | HOTKEY + Right     | `L`         |
| Screenshot           | HOTKEY + R3        | `F8`        |
| Fullscreen           | HOTKEY + L3        | `F`         |

With MagicEngine, only HOTKEY + START (or `Esc`) is available, to exit.

## Folders

<table><thead><tr><th width="259">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores, Mednafen, Mesen: game saves</td><td><code>saves\supergrafx</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\supergrafx\libretro.&#x3C;core></code></p><p>(e.g. <code>saves\supergrafx\libretro.mednafen_supergrafx</code>)</p></td></tr><tr><td>Mednafen: save states</td><td><code>saves\supergrafx\mednafen\sstates</code></td></tr><tr><td>Mesen: save states</td><td><code>saves\supergrafx\mesen\SaveStates</code></td></tr><tr><td>ares: game saves and save states</td><td><code>saves\supergrafx\ares</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\supergrafx\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\supergrafx\bizhawk\sstates\&#x3C;core></code></td></tr><tr><td>MagicEngine: saves</td><td><code>saves\supergrafx\magicengine</code></td></tr><tr><td>Cheat codes</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\bizhawk\supergrafx</code> (BizHawk)</p><p><code>cheats\magicengine\supergrafx</code> (MagicEngine)</p></td></tr><tr><td>Screenshots</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\mesen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\bizhawk\supergrafx</code></p><p><code>screenshots\magicengine</code></p></td></tr></tbody></table>

## Guides

### Other useful options

<table><thead><tr><th width="202">Emulator</th><th width="243">Option</th><th>Effect</th></tr></thead><tbody><tr><td>geargrafx core, Mesen</td><td><strong>EMULATION > CONSOLE TYPE</strong></td><td>By default, the emulator recognizes SuperGrafx games. <strong>SUPERGRAFX (JP)</strong> forces the console if a game is launched as a PC Engine game.</td></tr><tr><td>geargrafx core</td><td><strong>VISUAL RENDERING > PALETTE</strong></td><td><strong>STANDARD RGB</strong>, <strong>TURBOXRAY</strong> or <strong>KITRINX</strong>.</td></tr><tr><td>geargrafx core, Mesen</td><td><strong>NO SPRITE LIMIT</strong></td><td>Removes flickering when many objects are on screen (geargrafx: <strong>EMULATION</strong>, Mesen: <strong>VIDEO</strong>).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="315.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Broken or flickering graphics</td><td>The game is launched as a PC Engine game: rename it to <code>.sgx</code>, or set <strong>EMULATION > CONSOLE TYPE</strong> to <strong>SUPERGRAFX (JP)</strong> (geargrafx, Mesen).</td></tr><tr><td>A game does not start with FBNeo</td><td>FBNeo only reads archives named after its SuperGrafx sets. Use another core.</td></tr><tr><td>Player 2 does not respond</td><td>The multitap is needed: see the <a href="pc-engine-turbografx-16.md"><strong>PC Engine</strong></a> page. ares only emulates one player.</td></tr></tbody></table>
