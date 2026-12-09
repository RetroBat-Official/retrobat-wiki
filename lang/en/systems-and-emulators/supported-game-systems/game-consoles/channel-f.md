---
description: Fairchild
---

# Channel F

<div align="left"><figure><img src="../../../.gitbook/assets/image (861).png" alt="" width="427"><figcaption></figcaption></figure></div>

## Overview

The **Channel F** (Fairchild, 1976) is the first cartridge console built around a microprocessor, the Fairchild F8. Its controllers have a unique shape: a handle topped by a cap that you push, pull, tilt and twist. The console has four buttons (TIME, MODE, HOLD, START) used to pick the game and its settings. Hockey and Tennis are built in. A redesigned version, the **Channel F System II**, came out in 1979.

{% embed url="https://en.wikipedia.org/wiki/Fairchild_Channel_F" %}

## At a glance

<table><thead><tr><th width="244"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\channelf</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .rom .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: freechaf</td></tr><tr><td><strong>BIOS</strong></td><td><code>sl31253.bin</code> or <code>sl90025.bin</code>, and <code>sl31254.bin</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: freechaf, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: freechaf</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                         | For whom?     | Strengths                                                                              | Limitations            |
| -------------------------------- | ------------- | -------------------------------------------------------------------------------------- | ---------------------- |
| **libretro: freechaf** (default) | Everyone      | RetroAchievements, save states, console buttons on the controller.                     | —                      |
| **bizhawk: ChannelFHawk**        | BizHawk users | Choice of model (Channel F or System II) and region, save states in the RetroBat menu. | RESET on the keyboard. |

**When in doubt, keep libretro: freechaf.**

## BIOS

The console has two BIOS chips: PSU 1 and PSU 2.

<table><thead><tr><th width="131.75">File</th><th width="74">Folder</th><th width="351">md5</th><th>Role</th></tr></thead><tbody><tr><td><code>sl31253.bin</code></td><td><code>bios</code></td><td>ac9804d4c0e9d07e33472e3726ed15c3</td><td>Channel F PSU 1</td></tr><tr><td><code>sl90025.bin</code></td><td><code>bios</code></td><td>95d339631d867c8f1d15a5f2ec26069d</td><td>Channel F System II PSU 1</td></tr><tr><td><code>sl31254.bin</code></td><td><code>bios</code></td><td>da98f4bb3242ab80d76629021bb27585</td><td>PSU 2 (both models)</td></tr></tbody></table>

* One of the two PSU 1 files is enough. With both, freechaf uses `sl90025.bin`.
* With BizHawk, the model chosen in **EMULATION > CONSOLE MODEL** needs its PSU 1: `sl31253.bin` for CHANNELF, `sl90025.bin` for CHANNELF II.
* Without BIOS, freechaf switches to an experimental mode (on-screen message): some games may not work properly.

## Which game format?

<table><thead><tr><th width="172.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. The controller cap is split between the D-pad and the buttons.

| RetroBat controller | libretro: freechaf                        | bizhawk: ChannelFHawk    |
| ------------------- | ----------------------------------------- | ------------------------ |
| D-pad Up / Down     | Push forward / pull back                  | Push forward / pull back |
| D-pad Left / Right  | Tilt left / right                         | Tilt left / right        |
| SOUTH               | Press the cap down                        | Press the cap down       |
| EAST                | Twist right                               | Twist right              |
| NORTH               | Lift the cap                              | Lift the cap             |
| WEST                | Twist left                                | Twist left               |
| START               | Switch to the console buttons (see below) | START (console)          |
| SELECT              | Swap the left and right controllers       | HOLD (console)           |
| L3 / R3             | —                                         | TIME / MODE (console)    |
| Keyboard            | —                                         | RESET: `Backspace`       |

<div align="left"><figure><img src="../../../.gitbook/assets/image (862).png" alt="" width="338"><figcaption></figcaption></figure></div>

### Console buttons with freechaf

The TIME, MODE, HOLD and START console buttons start the game and choose the game, speed or duration.

1. Press **START**: a strip with the console buttons appears.
2. Choose the button with D-pad **Left / Right**.
3. Press a controller button (SOUTH, EAST, NORTH or WEST) to press the console button.
4. Press **START** again to go back to the game controller.

### Games played with the right controller

On the console, many single-player games use the right controller (player 2).

* With freechaf, press **SELECT** to swap the controllers.
* With BizHawk, enable **CONTROLS > SWAP CONTROLLERS**.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. BizHawk uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="279">Content</th><th>Folder</th></tr></thead><tbody><tr><td>freechaf core: save states</td><td><code>saves\channelf\libretro.freechaf</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\channelf\bizhawk\sstates\ChannelFHawk</code></td></tr><tr><td>BizHawk: screenshots</td><td><code>screenshots\bizhawk\channelf</code></td></tr></tbody></table>

## Guides

### Other useful options

<table><thead><tr><th width="218.25">Emulator</th><th width="230.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td>bizhawk: ChannelFHawk</td><td><strong>EMULATION > CONSOLE MODEL</strong></td><td>CHANNELF (default) or CHANNELF II.</td></tr><tr><td>bizhawk: ChannelFHawk</td><td><strong>EMULATION > CONSOLE REGION</strong></td><td>NTSC (default) or PAL.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="322.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>"Couldn't load BIOS" message with freechaf</td><td>Put <code>sl31254.bin</code> and <code>sl31253.bin</code> (or <code>sl90025.bin</code>) in <code>bios</code>.</td></tr><tr><td>The controller does nothing</td><td>The game expects the right controller: see <a href="channel-f.md#games-played-with-the-right-controller"><strong>Games played with the right controller</strong></a>.</td></tr><tr><td>The game stays on the selection screen</td><td>Start the game with the console buttons: see <a href="channel-f.md#console-buttons-with-freechaf"><strong>Console buttons with freechaf</strong></a>.</td></tr></tbody></table>
