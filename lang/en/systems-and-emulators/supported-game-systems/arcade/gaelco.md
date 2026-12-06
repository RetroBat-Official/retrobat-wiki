---
description: Gaelco, S.A.
---

# Gaelco

<div align="left"><figure><img src="../../../.gitbook/assets/image (585).png" alt="" width="341"><figcaption></figcaption></figure></div>

## Overview

**Gaelco** is a Spanish arcade developer based in Barcelona, known for Big Karnak, World Rally or Radikal Bikers. From the mid-1990s, Gaelco makes 3D games on three generations of boards, all gathered in the RetroBat **Gaelco** system:

* **Gaelco 3D** board (1996-1999), Gaelco's own 3D board: **Speed Up** (1996), **Surf Planet** (1997), **Radikal Bikers** (1998), **Football Power** (1999);
* **C82** board (1999), released in the United States by Namco: **Rolling Extreme** (1999);
* boards built around a **PowerVR** graphics chip (Neon 250 card): **Smashing Drive** (2000), **ATV Track** (2002), **Gaelco Football** (2002).

RetroBat offers four emulators: **Odin** (default), a low-level emulator of the Gaelco and Hikaru boards that runs all these games, **Demul** for the PowerVR games, and **MAME** (standalone or libretro core) for the Gaelco 3D games.

{% embed url="https://en.wikipedia.org/wiki/Gaelco" %}

## At a glance

<table><thead><tr><th width="245.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\gaelco</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip</td></tr><tr><td><strong>Default emulator</strong></td><td>odin</td></tr><tr><td><strong>BIOS</strong></td><td>None (<code>tms32031.zip</code> for the Gaelco 3D games, see <a href="gaelco.md#bios">BIOS</a>)</td></tr><tr><td><strong>Controller configuration</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>Odin, libretro cores; Demul and MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores (Gaelco 3D games)</td></tr><tr><td><strong>Wheels</strong></td><td>Odin (ATV Track, Smashing Drive, Speed Up, Radikal Bikers, Rolling Extreme, Surf Planet)</td></tr></tbody></table>

## Which emulator to choose?

| Emulator                                       | Games                                                             | Strengths                                                                                                                                                                                     | Limits                                                                  |
| ---------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **odin** (default)                             | All                                                               | Low-level emulator of the Gaelco boards: controls set per game, higher resolution, widescreen hack, CRT filters of the Gaelco monitors, save states, force feedback wheel, controller rumble. | Gaelco support is recent.                                               |
| **demul**                                      | PowerVR (Smashing Drive, ATV Track, Gaelco Football)              | Long-standing emulator, also used for the Naomi and the Atomiswave.                                                                                                                           | Same button layout for every game. Save states not managed by RetroBat. |
| **libretro: mame**, **mame2016**, **mame2014** | Gaelco 3D (Speed Up, Surf Planet, Radikal Bikers, Football Power) | MAME in RetroArch: save states, netplay.                                                                                                                                                      | Imperfect graphics. `tms32031.zip` needed (see [BIOS](gaelco.md#bios)). |
| **mame64** (MAME)                              | Gaelco 3D                                                         | Standalone MAME.                                                                                                                                                                              | Imperfect graphics. Save states with hotkeys.                           |

MAME does not run the PowerVR games nor Rolling Extreme (flagged as not working). **If in doubt, keep Odin.**

## BIOS

No BIOS is needed for the PowerVR games and Rolling Extreme.

The Gaelco 3D games use the `c31boot.bin` file (16,384 bytes, CRC `bddc2763`). It is already in a non-merged romset. Otherwise, put **`tms32031.zip`** (or `tms320c31.zip`, Odin only) in the `bios` folder or next to the games in `roms\gaelco`.

<table><thead><tr><th width="149">File</th><th width="205.5">Folder</th><th width="174.75">For</th><th>Required</th></tr></thead><tbody><tr><td><code>tms32031.zip</code> (contains <code>c31boot.bin</code>)</td><td><code>bios</code> or <code>roms\gaelco</code></td><td>Gaelco 3D games (Odin, MAME)</td><td>Only without a non-merged romset</td></tr><tr><td><code>tms320c31.zip</code></td><td><code>bios</code> or <code>roms\gaelco</code></td><td>Gaelco 3D games (Odin)</td><td>Same, alternative to <code>tms32031.zip</code></td></tr></tbody></table>

RetroBat checks these files as optional BIOS.

## Which game format?

Games are MAME `.zip` archives, to be kept as they are, without extracting or renaming them:

<table><thead><tr><th width="127.75">Board</th><th width="155">Game</th><th width="220.75">Set</th><th>Other versions (need the parent)</th></tr></thead><tbody><tr><td>Gaelco 3D</td><td>Speed Up</td><td><code>speedup</code></td><td><code>speedup21</code>, <code>speedup20</code>, <code>speedup20a</code>, <code>speedup12</code>, <code>speedup10</code></td></tr><tr><td>Gaelco 3D</td><td>Surf Planet</td><td><code>surfplnt</code></td><td><code>surfplnt40</code>, <code>surfplnt31</code>, <code>surfplnt30</code>, <code>surfplnt20</code>, <code>surfplnt12</code>, <code>surfplnt10</code></td></tr><tr><td>Gaelco 3D</td><td>Radikal Bikers</td><td><code>radikalb</code></td><td><code>radikalba</code></td></tr><tr><td>Gaelco 3D</td><td>Football Power</td><td><code>footbpow14</code> (Odin), <code>footbpow</code> (MAME parent)</td><td><code>footbpow12</code>, <code>footbpow11</code></td></tr><tr><td>C82</td><td>Rolling Extreme</td><td><code>rollext</code></td><td>—</td></tr><tr><td>PowerVR</td><td>Smashing Drive</td><td><code>smashdrv</code></td><td><code>smashdrvb</code>, <code>smashdrvs</code></td></tr><tr><td>PowerVR</td><td>ATV Track</td><td><code>atvtrack</code></td><td><code>atvtracka</code></td></tr><tr><td>PowerVR</td><td>Gaelco Football</td><td><code>gfootbal</code></td><td>—</td></tr></tbody></table>

The other versions need their parent game in the same folder, unless you use a non-merged romset.

Rolling Extreme needs the good dump of the `roe.ic17` file (CRC `30f51686`). An older romset with a bad dump (CRC `a52bf5a1`) does not start.

## Controls

### Automatic configuration

RetroBat configures the controllers automatically for all emulators. The **AUTOCONFIGURE CONTROLLERS** option lets you keep your own configuration.

For every game: **SELECT** = coin, **L3** = Service, **R3** = Test. On the keyboard: 1 = Start, 5 = coin, 9 = Service, 0 = Test. Gaelco cabinets have a single coin input and a single Service button.

### Odin

Buttons are set per game in `odin.yml` (`system\resources\inputmapping`, editable copy in `user\inputmapping`):

<table><thead><tr><th width="232.75">Game</th><th>Controls</th></tr></thead><tbody><tr><td>Speed Up</td><td>Left stick: wheel; R2 / L2: gas / brake; L1 / R1: gear down / up; WEST: view; D-pad up / down: volume; START: Start</td></tr><tr><td>Surf Planet</td><td>Left stick: surfboard; D-pad up / down: volume; START: Start</td></tr><tr><td>Radikal Bikers</td><td>Left stick: handlebar; R2 / L2: accelerator / brake; SOUTH: handle up; WEST: view; D-pad up / down: volume; START: Start</td></tr><tr><td>Football Power, 2 players</td><td>D-pad or left stick: move; SOUTH, EAST: buttons 1, 2; right stick: kick the ball; START: Start</td></tr><tr><td>Rolling Extreme</td><td>Left stick: handlebar; L2 / R2: left / right brakes; L1 / R1: left / right smash; WEST: view; D-pad up / down: volume; START: Start</td></tr><tr><td>Smashing Drive</td><td>Left stick: steering; R2 / L2: gas / brake; START: horn (Start); D-pad up / down: volume</td></tr><tr><td>ATV Track</td><td>Left stick: handlebar; R2: throttle; L2 / R1: left / right brakes; START: Start</td></tr><tr><td>Gaelco Football, 2 players</td><td>D-pad or left stick: move; SOUTH, EAST, WEST: buttons 1, 2, 3; right stick: kick the ball (pull the stick back first to lift the ball); START: Start</td></tr></tbody></table>

In Gaelco Football and Football Power, the right stick kicks: **R3** does not open the test menu, use the **0** key of the keyboard.

Options of the **CONTROLS** menu:

* **JOYSTICK DEADZONE**: deadzone of the sticks (3 % by default).
* **ENABLE RUMBLE**: the controller shakes like the cabinet, for example the shaking seat of ATV Track (on by default).
* **EXTERNAL OUTPUTS**: sends the lamps and the drive board to external tools (Hook Of The Reaper, QMamehook...).
* **KEEP CALIBRATION** (experimental): ATV Track, Smashing Drive, Speed Up and Rolling Extreme learn the range of the wheel, pedals and handlebar at each power-on. With this option, they start with the ranges learned last time.
* **TEST/SERVICE ON L3/R3**: on by default. Turned off, Test and Service are only on the keyboard (0 / 9).

### Demul

Demul (PowerVR games only) uses the same layout for every game:

<table><thead><tr><th width="199">Cabinet button</th><th>Controller</th></tr></thead><tbody><tr><td>Buttons 1 to 4</td><td>SOUTH, EAST, WEST, NORTH</td></tr><tr><td>Buttons 5 to 8</td><td>L1, R1, L2, R2</td></tr><tr><td>Analog controls</td><td>Left stick and right stick</td></tr><tr><td>Directions</td><td>D-pad</td></tr><tr><td>Start</td><td>START</td></tr></tbody></table>

The **CONTROLS > ANALOG DEADZONE** option sets the deadzone of the sticks. **CONTROLS > TEST/SERVICE ON L3/R3** removes Test and Service from the controller.

### MAME

MAME and lr-mame (Gaelco 3D games) use the common RetroBat MAME controls: see the MAME page. With MAME, **R3** / **L3** are Test / Service (**CONTROLS > TEST/SERVICE ON L3/R3**); with lr-mame, Test is on the **0** key of the keyboard.

### Wheels

With Odin, ATV Track, Smashing Drive, Speed Up, Radikal Bikers, Rolling Extreme and Surf Planet are played with a wheel. Enable **WHEELS > ENABLE WHEEL**: the wheel becomes player 1. ATV Track, Smashing Drive, Speed Up and Rolling Extreme have force feedback.

* ATV Track: the wheel is the handlebar; the brake pedal and the right paddle work the right brake, the left paddle the left brake.
* Radikal Bikers: the accelerator of the cabinet is a button, pressed when the gas pedal is halfway down.
* Rolling Extreme: the wheel is the handlebar; the gas pedal and the right paddle work the right brake, the brake pedal and the left paddle the left brake.
* Surf Planet: the wheel tilts the surfboard.
* **WHEEL ROTATION**: degrees of rotation to reach full lock (270° by default).
* **FORCE FEEDBACK STRENGTH**: from 50 to 200 %, or off.
* Buttons are set per wheel type in `model3_wheels.yml` (the same file as Supermodel). Odin reads `odin_wheels.yml` first if it exists.

For more details on wheels, see the [**Wheels**](../../../controllers/supported-controllers/wheels.md) page.

### Hotkeys

#### **Odin**

<table><thead><tr><th width="192">Hotkey</th><th width="218">Action</th><th>Keyboard</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Quit</td><td>Escape</td></tr><tr><td><strong>HOTKEY + SOUTH</strong></td><td>Odin menu</td><td>F10</td></tr><tr><td><strong>HOTKEY + WEST</strong></td><td>Save state</td><td>F2</td></tr><tr><td><strong>HOTKEY + NORTH</strong></td><td>Load state</td><td>F4</td></tr><tr><td><strong>L3</strong> / <strong>R3</strong></td><td>Service / Test</td><td>9 / 0</td></tr><tr><td>—</td><td>Pause</td><td>P</td></tr><tr><td>—</td><td>Reset</td><td>Ctrl + R</td></tr><tr><td>—</td><td>Fullscreen</td><td>F11 or Alt + Enter</td></tr></tbody></table>

Odin's own controller shortcuts also stay available with the **Guide** button: Guide alone = menu, Guide + SELECT = pause, Guide + R1 / L1 = save / load, Guide + START = quit. Keyboard keys can be customized, see the [**Hotkeys**](../../../navigation/hotkeys.md) page.

#### **Demul**

| Hotkey             | Action           | Keyboard    |
| ------------------ | ---------------- | ----------- |
| **HOTKEY + START** | Quit             |             |
| **HOTKEY + WEST**  | Demul save state | F2          |
| **HOTKEY + NORTH** | Demul load state | F4          |
| **HOTKEY + L3**    | Fullscreen       | Alt + Enter |

Demul save states stay in Demul: they do not show up in the save state manager.

#### MAME

lr-mame uses the RetroArch hotkeys, standalone MAME the common RetroBat hotkeys: see the [**MAME**](mame.md) page.

## Folders

<table><thead><tr><th width="344">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Odin: NVRAM (cabinet settings and high scores)</td><td><code>saves\gaelco\odin</code></td></tr><tr><td>Odin: save states (managed by RetroBat)</td><td><code>saves\gaelco\odin\sstates</code></td></tr><tr><td>Odin: save states (emulator folder, one per game)</td><td><code>saves\gaelco\odin\states</code></td></tr><tr><td>Odin: configuration</td><td><code>emulators\odin\odin.ini</code></td></tr><tr><td>Odin: log (launch errors)</td><td><code>emulators\odin\odin.log</code></td></tr><tr><td>Odin: button mapping</td><td><code>system\resources\inputmapping\odin.yml</code> (editable copy in <code>user\inputmapping</code>)</td></tr><tr><td>Odin: wheel buttons</td><td><code>system\resources\inputmapping\wheels\model3_wheels.yml</code> (or <code>user\inputmapping\odin_wheels.yml</code>)</td></tr><tr><td>Demul: NVRAM</td><td><code>saves\gaelco\demul</code></td></tr><tr><td>Demul: configuration</td><td><code>emulators\demul\Demul.ini</code>, <code>padDemul.ini</code></td></tr><tr><td>libretro cores: save states</td><td><code>saves\gaelco\libretro.&#x3C;core></code></td></tr><tr><td>MAME</td><td>See the MAME page</td></tr></tbody></table>

## Guides

### Service menu

The test menu of each cabinet gives access to the game settings (difficulty, credits, volume...). **R3** (or **0** on the keyboard) opens the test menu, **L3** (or **9**) moves in it. **CONTROLS > TEST/SERVICE ON L3/R3**, on by default, removes them from the controller.

### Game volume (Odin)

Speed Up, Surf Planet, Radikal Bikers, Rolling Extreme and Smashing Drive set their volume at each power-on. Change it with D-pad up / down during the game.

### Rolling Extreme calibration (Odin)

At each start, Rolling Extreme learns the range of its handlebar: turn the handlebar (left stick or wheel) fully to the left, then fully to the right, before playing. **CONTROLS > KEEP CALIBRATION** keeps the range learned last time.

### Save states (Odin)

Odin keeps a single save state per game, replaced at each **HOTKEY + WEST**. RetroBat copies each new state to a new slot: you find them all in the save state manager and can start the game from any of them.

### Other useful options

#### Odin

<table><thead><tr><th width="345.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>INTERNAL RESOLUTION</strong></td><td>Raises the rendering resolution (up to 6x).</td></tr><tr><td><strong>WIDESCREEN HACK</strong></td><td><strong>16:9</strong> or <strong>SCREEN</strong> (shape of your display): widens the main view of the game without stretching the picture, the 2D stays in the middle. No bezel nor CRT filter then. 4:3 (the cabinet) by default. All the games of the system, but not the older versions (<code>speedup21</code>…).</td></tr><tr><td><strong>VISUAL RENDERING > CRT FILTER</strong></td><td>Look of a Gaelco monitor (28 or 34 inch).</td></tr><tr><td><strong>VISUAL RENDERING > GAELCO 3D INTERLACING</strong></td><td>Gaelco 3D games: both fields are shown as on the cabinet (a moving object is seen twice). <strong>ONE PICTURE (EXPERIMENTAL)</strong> shows the older field only where nothing moves.</td></tr><tr><td><strong>VISUAL RENDERING > GAELCO 3D POLYGON EDGES</strong></td><td>Gaelco 3D games above the native resolution: <strong>WIDE</strong> draws each polygon a little wider, as the board does (fewer seams, a thin rim may show).</td></tr><tr><td><strong>AUDIO > SOUND BOARDS</strong></td><td>Woofer of the Gaelco cabinets, or seat speakers of Speed Up: main board only, mix (default) or 4 channels.</td></tr><tr><td><strong>AUDIO > WOOFER CUTOFF</strong></td><td>Speed Up: the seat woofer plays the lows below this frequency (120 Hz by default), or all its sound when off.</td></tr><tr><td><strong>USE EMULATOR BEZELS</strong></td><td>Bezels of the Odin-Artwork pack (to be extracted in <code>emulators\odin</code>) instead of the RetroBat decorations.</td></tr><tr><td><strong>DRIVERS > VIDEO</strong></td><td>OpenGL (default) or Vulkan.</td></tr></tbody></table>

#### **Demul**

**INTERNAL RESOLUTION**, **GAME ASPECT RATIO** (4:3, 16:9 or stretched). Demul always uses its old graphics plugin for these games.

## Known issues

| Issue                                                                       | Solution                                                                              |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| A version of a game (`speedup21`, `atvtracka`, `smashdrvb`…) does not start | Put the parent game in `roms\gaelco`, or use a non-merged romset.                     |
| A Gaelco 3D game does not start (missing `c31boot.bin`)                     | Put `tms32031.zip` in `bios` or `roms\gaelco` (see [**BIOS**](gaelco.md#bios)).       |
| Rolling Extreme does not start                                              | The `roe.ic17` file is a bad dump: use a romset with the good dump (CRC `30f51686`).  |
| Rolling Extreme: the handlebar turns badly                                  | Turn the handlebar fully to both sides at each start, or enable **KEEP CALIBRATION**. |
| A Gaelco 3D game or Rolling Extreme does not start with Demul               | Demul only runs the PowerVR games: use Odin.                                          |
| A PowerVR game or Rolling Extreme does not start with MAME                  | MAME does not run these games: use Odin.                                              |
| Gaelco Football or Football Power: R3 does not open the test menu           | The right stick kicks: use the **0** key of the keyboard.                             |
| Odin is not shown on the right monitor                                      | Enable **VIDEO > DISABLE FULLSCREEN**.                                                |
