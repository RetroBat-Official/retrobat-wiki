---
description: NEC
---

# PC Engine CD-ROM/TurboGrafx-CD

<div align="left"><figure><img src="../../../../.gitbook/assets/image (813).png" alt=""><figcaption></figcaption></figure></div>

## Overview

NEC's **CD-ROM²** was released in Japan in December 1988: it was the first CD drive for a game console. It connects to the **PC Engine**, and its BIOS is on a HuCard inserted in the console, the **System Card**. The CD brings cutscenes, voice acting and CD-quality music.

Several generations followed:

* **CD-ROM²** (1988): System Cards 1.0 and 2.x;
* **Super CD-ROM²** (1991): System Card 3.0, with more memory, required by most games;
* **Arcade CD-ROM²** (1994): Arcade Card, even more memory, for conversions of Neo Geo games (Art of Fighting, Fatal Fury Special, World Heroes 2…).

In North America, the add-on was released in 1989 as the **TurboGrafx-CD**. The PC Engine Duo and TurboDuo consoles include the drive. The library includes classics such as Ys Book I & II, Akumajō Dracula X: Chi no Rondo (Rondo of Blood), Gate of Thunder, Lords of Thunder, Snatcher and Tengai Makyō II.

{% embed url="https://en.wikipedia.org/wiki/TurboGrafx-16#Add-ons" %}

## At a glance

<table><thead><tr><th width="250.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\pcenginecd</code></td></tr><tr><td><strong>Extensions</strong></td><td>.pce .cue .ccd .iso .cso .img .bin .chd .m3u .zip .7z .squashfs</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mednafen_pce</td></tr><tr><td><strong>BIOS</strong></td><td><code>syscard3.pce</code> required (see below)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, BizHawk; Mednafen, Mesen and ares with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>mednafen and geargrafx cores, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr><tr><td><strong>Optional BIOS</strong></td><td><code>syscard1.pce</code>, <code>syscard2.pce</code>, <code>gexpress.pce</code>, <code>pce_scdsys.zip</code> (FBNeo)</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                                           | For whom?      | Strengths                                                                                                                                                                  | Limits                                                                            |
| -------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **libretro: mednafen\_pce** (default)              | Everyone       | Beetle PCE, Mednafen's complete emulation: very accurate, detects Games Express games by itself, emulates the Arcade Card, System Card choice, RetroAchievements, netplay. | —                                                                                 |
| **libretro: mednafen\_pce\_fast**                  | Low-end PCs    | Lighter, faster version of Beetle PCE.                                                                                                                                     | Less accurate. Games Express games: choose the BIOS manually.                     |
| **libretro: geargrafx**                            | Curious users  | Recent and accurate emulator, automatic fast forward during loading.                                                                                                       | `.cue` and `.chd` formats only.                                                   |
| **libretro: fbneo**                                | FBNeo users    | Same settings as FBNeo's arcade games.                                                                                                                                     | Recent CD support. `pce_scdsys.zip` BIOS. `.cue`, `.ccd` and `.chd` formats only. |
| **mednafen** (standalone)                          | Mednafen users | Same emulation as the mednafen\_pce core.                                                                                                                                  | No `.chd`. No RetroAchievements. Save states with hotkeys.                        |
| **mesen**                                          | Mesen users    | Mesen 2: accurate emulation and debugging tools.                                                                                                                           | No RetroAchievements. Save states with hotkeys.                                   |
| **ares**                                           | Purists        | Very accurate emulation, picks the System Card required by the game by itself.                                                                                             | Single player only. No RetroAchievements. Save states with hotkeys.               |
| **bizhawk: HyperNyma**, **PCEHawk**, **TurboNyma** | BizHawk users  | Mednafen emulation (HyperNyma, TurboNyma) or BizHawk's own core (PCEHawk). RetroAchievements, save states in the RetroBat menu.                                            | No `.chd`.                                                                        |

**If in doubt, keep libretro: mednafen\_pce.**

## BIOS

CD games need the **System Card**. Put the files in `bios`.

<table><thead><tr><th width="170.75">File</th><th>Description</th><th>Used by</th></tr></thead><tbody><tr><td><code>syscard3.pce</code></td><td>Super CD-ROM² System Card 3.0 (Japan). <strong>Required</strong>, checked by RetroBat (md5 <code>38179df8f4ac870017db21ebcbf53114</code>).</td><td>All emulators</td></tr><tr><td><code>syscard1.pce</code></td><td>System Card 1.0. Optional, checked by RetroBat.</td><td>ares (games that require it), BIOS option of the mednafen and geargrafx cores</td></tr><tr><td><code>syscard2.pce</code></td><td>System Card 2.x. Optional, checked by RetroBat.</td><td>BIOS option of the mednafen and geargrafx cores</td></tr><tr><td><code>gexpress.pce</code></td><td>Games Express card. Optional, checked by RetroBat.</td><td>Games Express games</td></tr><tr><td><code>syscard2u.pce</code>, <code>syscard3u.pce</code></td><td>American System Cards (TurboGrafx-CD). Optional.</td><td>BIOS option of the mednafen_pce and mednafen_pce_fast cores</td></tr><tr><td><code>pce_scdsys.zip</code></td><td>FBNeo set of the System Card 3.0. Optional, checked by RetroBat. Also accepted in <code>bios\fbneo</code>.</td><td>fbneo core</td></tr></tbody></table>

Mesen reads its BIOS files from its own folder: RetroBat copies `syscard3.pce` and `gexpress.pce` there at launch. BizHawk recognizes the files by their content.

**Arcade CD-ROM²** games need no other file: the System Card 3.0 is enough, the Arcade Card is emulated.

## Which game format?

<table><thead><tr><th width="190.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.chd</strong></td><td>A single compressed file: the recommended format. Not with standalone Mednafen or BizHawk.</td></tr><tr><td><strong>.cue</strong> + <strong>.bin</strong></td><td>Disc image with its tracks (data and audio). Read by all emulators. Launch the <code>.cue</code>.</td></tr><tr><td><strong>.ccd</strong> + <strong>.img</strong></td><td>CloneCD image. Not with geargrafx.</td></tr><tr><td><strong>.m3u</strong></td><td>List of the discs of a multi-disc game. Not with geargrafx.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Game archive. Prefer <code>.chd</code>.</td></tr></tbody></table>

HuCard games go in `roms\pcengine`.

## Controls

RetroBat automatically configures controllers for all emulators. The controls are the same as on the PC Engine: 2-button pad, 6-button pad for a few fighting games, multitap to play with more people. For details, see the [**PC Engine**](pc-engine-turbografx-16.md) page.

<table><thead><tr><th width="204">RetroBat controller</th><th>PC Engine</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST</td><td>I</td></tr><tr><td>SOUTH</td><td>II</td></tr><tr><td>WEST</td><td>III (6-button pad)</td></tr><tr><td>NORTH</td><td>IV (6-button pad)</td></tr><tr><td>L1</td><td>V (6-button pad)</td></tr><tr><td>R1</td><td>VI (6-button pad)</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>RUN</td></tr><tr><td>L2</td><td>2 / 6-button switch (mednafen cores, Mednafen); 2-button pad (BizHawk); turbo II on / off (geargrafx core)</td></tr><tr><td>R2</td><td>6-button pad (BizHawk); turbo I on / off (geargrafx core)</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (815).png" alt="" width="338"><figcaption></figcaption></figure></div>

### Hotkeys

The libretro cores use the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

Mednafen, Mesen, ares and BizHawk use the RetroBat hotkeys:

<table><thead><tr><th width="202">Action</th><th width="230.5">Controller</th><th>Keyboard</th></tr></thead><tbody><tr><td>Exit</td><td>HOTKEY + START</td><td><code>Esc</code></td></tr><tr><td>Pause</td><td>HOTKEY + SOUTH</td><td><code>P</code></td></tr><tr><td>Save state</td><td>HOTKEY + WEST</td><td><code>F2</code></td></tr><tr><td>Load state</td><td>HOTKEY + NORTH</td><td><code>F4</code></td></tr><tr><td>Previous / next slot</td><td>HOTKEY + Down / Up</td><td><code>F6</code> / <code>F7</code></td></tr><tr><td>Rewind (if enabled)</td><td>HOTKEY + Left</td><td><code>Backspace</code></td></tr><tr><td>Fast forward (hold)</td><td>HOTKEY + Right</td><td><code>L</code></td></tr><tr><td>Screenshot</td><td>HOTKEY + R3</td><td><code>F8</code></td></tr><tr><td>Fullscreen</td><td>HOTKEY + L3</td><td><code>F</code></td></tr></tbody></table>

Mednafen has two more hotkeys for multi-disc games: HOTKEY + L1 (`F11`) ejects or inserts the disc, HOTKEY + R2 (`F10`) selects the next disc.

## Folders

<table><thead><tr><th width="281.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>BIOS</td><td><code>bios</code> (Mesen: copied to <code>emulators\mesen\Firmware</code>)</td></tr><tr><td>libretro cores, Mednafen, Mesen: game saves</td><td><code>saves\pcenginecd</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\pcenginecd\libretro.&#x3C;core></code></p><p>(e.g. <code>saves\pcenginecd\libretro.mednafen_pce</code>)</p></td></tr><tr><td>Mednafen: save states</td><td><code>saves\pcenginecd\mednafen\sstates</code></td></tr><tr><td>Mesen: save states</td><td><code>saves\pcenginecd\mesen\SaveStates</code></td></tr><tr><td>ares: game saves and save states</td><td><code>saves\pcenginecd\ares</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\pcenginecd\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\pcenginecd\bizhawk\sstates\&#x3C;core></code></td></tr><tr><td>Cheat codes</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\bizhawk\pcenginecd</code> (BizHawk)</p></td></tr><tr><td>Screenshots</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\mesen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\bizhawk\pcenginecd</code></p></td></tr></tbody></table>

## Guides

### Games Express games

Games Express games are unlicensed games released in Japan in 1993 and 1994. They require their own card: put `gexpress.pce` in `bios`.

* mednafen\_pce and geargrafx cores, Mednafen, Mesen, ares, BizHawk TurboNyma: the game is recognized and the card is picked automatically.
* mednafen\_pce\_fast core: choose **EMULATION > BIOS > GAMES EXPRESS** for these games.
* BizHawk HyperNyma and PCEHawk: use another emulator.

### Arcade CD-ROM² games

These games require the System Card 3.0 and the Arcade Card. Keep the default settings: the Arcade Card is emulated by the mednafen cores, and geargrafx detects it (**EMULATION > CDROM TYPE > AUTO**, or **ARCADE CDROM** to force it).

### Choosing the System Card

By default, all emulators use the System Card 3.0, which runs almost every game. To choose another one:

<table><thead><tr><th width="225.25">Emulator</th><th>Option</th></tr></thead><tbody><tr><td>mednafen_pce, mednafen_pce_fast cores</td><td><strong>EMULATION > BIOS</strong>: <strong>GAMES EXPRESS</strong>, <strong>SYSTEM CARD 1</strong>, <strong>SYSTEM CARD 2</strong>, <strong>SYSTEM CARD 3</strong>, <strong>SYSTEM CARD 2 US</strong>, <strong>SYSTEM CARD 3 US</strong></td></tr><tr><td>geargrafx core</td><td><strong>EMULATION > CDROM BIOS</strong>: <strong>SYSTEM CARD 3</strong>, <strong>SYSTEM CARD 1</strong>, <strong>SYSTEM CARD 2</strong>, <strong>GAME EXPRESS</strong></td></tr><tr><td>ares</td><td>Automatic choice based on the game</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (814).png" alt=""><figcaption></figcaption></figure></div>

### Other useful options

<table><thead><tr><th width="183.25">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>mednafen_pce core</td><td><strong>EMULATION > CD-ROM READING SPEED</strong></td><td>Shorter loading times, but some games may misbehave.</td></tr><tr><td>mednafen_pce core</td><td><strong>EMULATION > CD-ROM IMAGE CACHE</strong></td><td>Loads the whole disc into memory.</td></tr><tr><td>geargrafx core</td><td><strong>EMULATION > FAST FORWARD WHEN LOADING</strong></td><td>Runs at maximum speed during still, silent loading screens.</td></tr><tr><td>mednafen cores</td><td><strong>AUDIO > VOLUME ADPCM</strong>, <strong>VOLUME CDDA</strong>, <strong>VOLUME PSG CD</strong></td><td>Balance between voices, CD music and console sounds.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="342.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>A game does not start or shows a System Card screen</td><td><code>syscard3.pce</code> is missing from <code>bios</code>.</td></tr><tr><td>Mesen shows "PCE CD firmware is missing (syscard3.pce)"</td><td><code>syscard3.pce</code> is missing from <code>bios</code>.</td></tr><tr><td>A Games Express game stays on a black screen</td><td>Put <code>gexpress.pce</code> in <code>bios</code>. With mednafen_pce_fast, see <a href="pc-engine-cd-rom-turbografx-cd.md#games-express-games"><strong>Games Express games</strong></a>.</td></tr><tr><td>A game asks for the Arcade Card</td><td>Keep the System Card 3 and the default settings: see <a href="pc-engine-cd-rom-turbografx-cd.md#arcade-cd-rom-games"><strong>Arcade CD-ROM² games</strong></a>.</td></tr><tr><td>A <code>.chd</code> does not launch</td><td>Standalone Mednafen and BizHawk do not read <code>.chd</code>: use another emulator or the <code>.cue</code> + <code>.bin</code>.</td></tr><tr><td>FBNeo does not launch the game</td><td><code>pce_scdsys.zip</code> is missing from <code>bios</code>, or the game is not in <code>.cue</code>, <code>.ccd</code> or <code>.chd</code>.</td></tr><tr><td>Player 2 does not respond</td><td>The multitap is needed: see the <a href="pc-engine-turbografx-16.md"><strong>PC Engine</strong></a> page. ares only emulates one player.</td></tr><tr><td>Cho Aniki misbehaves</td><td>The game does not support the multitap, plugged in as soon as a 2nd controller is connected: set <strong>CONTROLS > ENABLE MULTITAP</strong> (mednafen_pce core) or <strong>USE MULTITAP</strong> (Mednafen) to <strong>NO</strong>. With mednafen_pce_fast, use another core.</td></tr></tbody></table>
