---
description: Namco
---

# Namco 357/369

<div align="left"><figure><img src="../../../.gitbook/assets/image (819).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

The **Namco System 357** (2007) is an arcade board based on the **PlayStation 3**. Its upgrades, the **System 359** and **System 369** (2011), run the same kind of games: **Tekken 6**, **Tekken Tag Tournament 2**, **Dragon Ball Zenkai Battle Royale**, the **Taiko no Tatsujin** series, and lightgun games: **Razing Storm**, **Deadstorm Pirates Special Edition**, **Dark Escape 4D**, **Sailor Zombie**.

In RetroBat, these games run through **TeknoParrot**, which starts its own version of the **RPCS3** PlayStation 3 emulator.

{% embed url="https://en.wikipedia.org/wiki/Namco_System_357" %}

## At a glance

<table><thead><tr><th width="252.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\namco3xx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.game (folder)</td></tr><tr><td><strong>Default emulator</strong></td><td>teknoparrot</td></tr><tr><td><strong>BIOS</strong></td><td>PS3 firmware <code>PS3UPDAT.PUP</code> (installed on first launch)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, per game (<code>teknoparrot.yml</code> file); lightguns for shooting games</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="193.25">Emulator</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>teknoparrot</strong> (only emulator)</td><td>Starts the TeknoParrot RPCS3 with each game's settings. Controllers and lightguns set up by RetroBat, DemulShooter for shooting games.</td><td>No save states. The TeknoParrot RPCS3 and the PS3 firmware are needed (see below).</td></tr></tbody></table>

The TeknoParrot **RPCS3** component is downloaded with the TeknoParrot updates. If it is missing, RetroBat shows a message when the game starts: run `emulators\teknoparrot\TeknoParrotUi.exe` and install the updates.

## BIOS

The games need the [**PlayStation 3 firmware**](../game-consoles/sony/playstation-3.md#bios) (`PS3UPDAT.PUP`, version 4.90 or later), installed in the TeknoParrot RPCS3.

Put `PS3UPDAT.PUP` in the `bios` folder. The first time a game is started, RetroBat installs it in `emulators\teknoparrot\RPCS3`, then returns: start the game again. If the file is missing, a message says so.

<table><thead><tr><th width="162">File</th><th width="163">Folder</th><th>Checked by RetroBat</th></tr></thead><tbody><tr><td><code>PS3UPDAT.PUP</code></td><td><code>bios</code></td><td>Yes (optional: not needed once installed)</td></tr></tbody></table>

## Which game format should I use?

Each game is a **folder** (copy of the arcade machine hard drive) whose name ends with `.game`. The game `EBOOT.BIN` file is in `dev_hdd0\game\SCEEXE000\USRDIR`.

### Adding games

Just rename the game folder with "**.game**" at the end:

<div align="left"><figure><img src="https://i.imgur.com/iXgbPwZ.png" alt=""><figcaption></figcaption></figure></div>

The folder name (without `.game`) must be the game's TeknoParrot profile name: this is how RetroBat finds the game settings. A `<profile>.tprofile` file in the game folder lets you keep another folder name.

| Game                              | Folder name          | Type             |
| --------------------------------- | -------------------- | ---------------- |
| Tekken 6                          | `Tekken6.game`       | Fighting         |
| Tekken 6: Bloodline Rebellion     | `Tekken6BR.game`     | Fighting         |
| Tekken Tag Tournament 2           | `ttt2.game`          | Fighting         |
| Tekken Tag Tournament 2 Unlimited | `ttt2u.game`         | Fighting         |
| Dragon Ball Zenkai Battle Royale  | `dbzenkai.game`      | Fighting         |
| Razing Storm                      | `RazingStorm.game`   | Lightgun shooter |
| Deadstorm Pirates Special Edition | `DSPS.game`          | Lightgun shooter |
| Dark Escape 4D                    | `DarkEscape4D.game`  | Lightgun shooter |
| Sailor Zombie: AKB48              | `AKB48.game`         | Lightgun shooter |
| Taiko no Tatsujin Momoiro         | `taikomomoiro.game`  | Rhythm           |
| Taiko no Tatsujin Sorairo         | `taikosorairo.game`  | Rhythm           |
| Taiko no Tatsujin Kimidori        | `taikokimidori.game` | Rhythm           |
| Taiko no Tatsujin Murasaki        | `taikomurasaki.game` | Rhythm           |
| Taiko no Tatsujin White           | `taikowhite.game`    | Rhythm           |
| Taiko no Tatsujin Red             | `taikored.game`      | Rhythm           |
| Taiko no Tatsujin Yellow          | `taikoyellow.game`   | Rhythm           |
| Taiko no Tatsujin Blue            | `taikoblue.game`     | Rhythm           |
| Taiko no Tatsujin Green           | `taikogreen.game`    | Rhythm           |
| Wadaiko Master                    | `wadaikomaster.game` | Rhythm           |

```
roms\
└─ namco3xx\
   └─ ttt2.game\
      └─ dev_hdd0\
         └─ game\
            └─ SCEEXE000\
               └─ USRDIR\
                  └─ EBOOT.BIN
```

<div align="left"><figure><img src="../../../.gitbook/assets/image (820).png" alt=""><figcaption></figcaption></figure></div>

## Controls

RetroBat sets up the controllers per game with the `system\resources\inputmapping\teknoparrot.yml` file (see the [**TeknoParrot**](teknoparrot.md) page to change it). Player 2 uses the second controller.

Buttons shared by all games:

<table><thead><tr><th width="227.75">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Coin</td><td>SELECT</td></tr><tr><td>Start</td><td>START</td></tr><tr><td>Test</td><td>R3</td></tr><tr><td>Service</td><td>L3</td></tr></tbody></table>

### Fighting games

| Action                 | Tekken 6, Tekken 6 BR | Tekken Tag Tournament 2, Unlimited | Dragon Ball Zenkai Battle Royale |
| ---------------------- | --------------------- | ---------------------------------- | -------------------------------- |
| Directions             | D-pad                 | D-pad                              | D-pad                            |
| Left punch / Button 1  | WEST                  | WEST                               | WEST                             |
| Right punch / Button 2 | NORTH                 | NORTH                              | NORTH                            |
| Left kick / Button 4   | SOUTH                 | SOUTH                              | SOUTH                            |
| Right kick / Button 5  | EAST                  | EAST                               | EAST                             |
| Tag / Button 3         | —                     | R1                                 | R1                               |

### Taiko no Tatsujin, Wadaiko Master

<table><thead><tr><th width="282.75">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Drum left center (Don)</td><td>SOUTH</td></tr><tr><td>Drum right center (Don)</td><td>EAST</td></tr><tr><td>Drum left rim (Ka)</td><td>WEST</td></tr><tr><td>Drum right rim (Ka)</td><td>NORTH</td></tr><tr><td>Choice up / down</td><td>D-pad up / down</td></tr></tbody></table>

### Shooting games with a controller

<table><thead><tr><th>Action</th><th width="162">Razing Storm</th><th>Deadstorm Pirates SE, Dark Escape 4D, Sailor Zombie</th></tr></thead><tbody><tr><td>Aim</td><td>Right stick</td><td>Right stick</td></tr><tr><td>Shoot</td><td>R2</td><td>R2 (right trigger), L2 (left trigger)</td></tr><tr><td>Foot pedal</td><td>L2</td><td>—</td></tr><tr><td>Confirm (menus)</td><td>SOUTH</td><td>SOUTH</td></tr><tr><td>Choice up / down</td><td>D-pad</td><td>D-pad</td></tr><tr><td>Ship wheel (Deadstorm Pirates SE)</td><td>—</td><td>Left stick</td></tr><tr><td>2D / 3D toggle (Dark Escape 4D)</td><td>—</td><td>NORTH</td></tr></tbody></table>

To turn the Deadstorm Pirates SE wheel with the d-pad, enable **CONTROLS > ALLOW DPAD FOR STEERING**.

## Lightguns

The four shooting games can be played with lightguns (up to two guns): enable **GUNS > ENABLE GUN**. See the [**Gun controls**](../../../controllers/gun_controls.md) page.

<table><thead><tr><th width="352.75">Action</th><th>Lightgun</th></tr></thead><tbody><tr><td>Shoot (left trigger)</td><td>Left click</td></tr><tr><td>Right trigger / foot pedal (Razing Storm)</td><td>Right click</td></tr><tr><td>2D / 3D toggle (Dark Escape 4D)</td><td>Middle click</td></tr><tr><td>Player 1 / player 2 start</td><td>Keyboard 1 / 2</td></tr><tr><td>Coin</td><td>Keyboard 5</td></tr><tr><td>Test / Service</td><td>Keyboard 0 / 9</td></tr><tr><td>Confirm, choice up / down</td><td>Keyboard Enter, arrows</td></tr></tbody></table>

**GUNS > COIN\START BUTTONS** sets where these buttons are (ON GUN, ON KEYBOARD, TEST/SERVICE ON KEYBOARD).

The four games are compatible with **DemulShooter** (**GUNS > USE DEMULSHOOTER**).

## Hotkeys

<table><thead><tr><th width="271.5">Hotkey</th><th>Action</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Quit</td></tr></tbody></table>

No save states.

## Folders

<table><thead><tr><th width="340.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\namco3xx</code></td></tr><tr><td>PS3 firmware (before install)</td><td><code>bios\PS3UPDAT.PUP</code></td></tr><tr><td>TeknoParrot</td><td><code>emulators\teknoparrot</code></td></tr><tr><td>TeknoParrot RPCS3 (installed firmware, <code>config.yml</code>)</td><td><code>emulators\teknoparrot\RPCS3</code></td></tr><tr><td>Game profiles / per-game settings</td><td><code>emulators\teknoparrot\GameProfiles</code> / <code>emulators\teknoparrot\UserProfiles</code></td></tr><tr><td>Controller and lightgun mapping</td><td><code>system\resources\inputmapping\teknoparrot.yml</code> (editable copy: <code>user\inputmapping\teknoparrot.yml</code>)</td></tr></tbody></table>

## Useful options

| Option                                 | Effect                                                                                                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **INTERNAL RESOLUTION**                | From 25 to 800 % of the base resolution (1280 × 720). Improve the resolution at the cost of increased performance requirements. |
| **VIDEO > WRITE COLOR BUFFERS**        | Enable this option if you get missing graphics or broken lighting ingame. Always on for shooting games.                         |
| **DRIVERS > VIDEO**                    | VULKAN (default) or OPENGL.                                                                                                     |
| **DRIVERS > INPUT**                    | DIRECTINPUT, XINPUT or RAW INPUT (XInput chosen automatically for an XInput controller).                                        |
| **VIDEO > FULLSCREEN MODE**            | WINDOWED or fullscreen.                                                                                                         |
| **USER INTERFACE > SHOW MOUSE CURSOR** | Shows the cursor (hidden by default).                                                                                           |

## Known issues

<table><thead><tr><th width="336.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>"TeknoParrot RPCS3 is not installed" message</td><td>Run <code>emulators\teknoparrot\TeknoParrotUi.exe</code> and install the updates (RPCS3 component).</td></tr><tr><td>"PS3 firmware is not installed" message</td><td>Put <code>PS3UPDAT.PUP</code> in <code>bios</code>, start the game (install), then start it again.</td></tr><tr><td>"Unable to find game profile" message</td><td>Rename the folder with the profile name (see <a href="namco3xx.md#which-game-format-should-i-use"><strong>Which game format should I use?</strong></a>).</td></tr><tr><td>Missing graphics, wrong lighting</td><td>Enable <strong>VIDEO > WRITE COLOR BUFFERS</strong>.</td></tr><tr><td>Slow game</td><td>Keep <strong>INTERNAL RESOLUTION</strong> at 100 % and the VULKAN driver.</td></tr></tbody></table>
