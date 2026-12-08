---
description: Epoch Co.
---

# Super Cassette Vision

<div align="left"><figure><img src="../../../../.gitbook/assets/image (866).png" alt="" width="300"><figcaption></figcaption></figure></div>

## Overview

The **Super Cassette Vision** (Epoch, 1984) follows the Cassette Vision. It uses a NEC µPD7801 processor and detachable two-button controllers; a keypad (digits, CL, EN) sits on the console. About thirty games came out in Japan. In France, it was sold by Yeno.

{% embed url="https://en.wikipedia.org/wiki/Super_Cassette_Vision" %}

## At a glance

<table><thead><tr><th width="221.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\scv</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: emuscv</td></tr><tr><td><strong>BIOS</strong></td><td><code>upd7801g.s01</code> (emuscv), <code>scv.zip</code> (MAME)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator; keypad on the keyboard with MAME</td></tr><tr><td><strong>Save states</strong></td><td>libretro: emuscv, libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="149">Emulator</th><th width="134.25">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: emuscv</strong> (default)</td><td>Everyone</td><td>On-screen console keypad, choice of model (Japanese or French Yeno).</td><td>No netplay.</td></tr><tr><td><strong>libretro: mame</strong></td><td>MAME users</td><td>Save states, netplay.</td><td>Keypad on the keyboard.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Keypad on the keyboard. Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: emuscv.**

## BIOS

<table><thead><tr><th width="136">File</th><th width="153.75">Folder</th><th width="193.5">md5</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>upd7801g.s01</code></td><td><code>bios</code></td><td>635a978fd40db9a18ee44eff449fc126</td><td>Console BIOS</td><td>libretro: emuscv (required)</td></tr><tr><td><code>scv.zip</code></td><td><code>bios</code></td><td></td><td><code>upd7801g.s01</code>, <code>epochtv.chr.s02</code>, <code>upd1771c-017.s03</code></td><td>libretro: mame, mame64 (required)</td></tr><tr><td><code>scv.xml</code></td><td><code>bios\mame\hash</code></td><td></td><td>MAME cartridge list</td><td>libretro: mame, mame64</td></tr></tbody></table>

emuscv also accepts the BIOS named `upd7801g.bin`, `upd7801g.bios`, `bios.rom` or `bios.bin`.

## Which game format?

<table><thead><tr><th width="135.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong></td><td>Compressed cartridge, or romset from the MAME <code>scv</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. The controller has two buttons, left and right.

<table><thead><tr><th width="187">RetroBat controller</th><th>libretro: emuscv</th><th>MAME (libretro: mame, mame64)</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>Joystick</td><td>Joystick</td></tr><tr><td>Right stick</td><td>Joystick</td><td>—</td></tr><tr><td>SOUTH</td><td>Left button</td><td>Left button</td></tr><tr><td>EAST</td><td>Right button</td><td>Right button</td></tr><tr><td>L1 / R1</td><td>Left / right button</td><td>—</td></tr><tr><td>START</td><td>Both buttons and the keypad EN key</td><td>—</td></tr><tr><td>SELECT</td><td>Show or hide the on-screen keypad</td><td>—</td></tr></tbody></table>

### Console keypad

The keypad (digits, CL, EN, POWER, RESET, PAUSE) is used to choose the level or the number of players.

**With emuscv**, press **SELECT** to show the keypad on screen:

* the D-pad moves the cursor;
* EAST or R1 presses the key and keeps the keypad shown;
* SOUTH or L1 presses the key and closes the keypad;
* START presses EN and closes the keypad.

The keypad is also on the keyboard: digits `0` to `9`, `Enter` for EN, `Backspace` or `Delete` for CL, `F9` for PAUSE, `F11` for RESET, `F12` for POWER.

**With MAME**, the keypad is on the keyboard's numeric keypad: `0` to `9`, `-` for CL, `+` for EN; the console pause is on `O`. To play without a keyboard, create a [**PadToKey**](../../../../controllers/pad2key.md) profile that puts these keys on the controller.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="317.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>emuscv core: cartridge saves (<code>.save</code>)</td><td><code>saves\scv</code></td></tr><tr><td>emuscv core: save states</td><td><code>saves\scv\libretro.emuscv</code></td></tr><tr><td>mame core: save states</td><td><code>saves\scv\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Other useful options

<table><thead><tr><th width="160.75">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>libretro: emuscv</td><td><strong>EMULATION > CONSOLE TYPE</strong></td><td>EPOCH (Japanese, 60 Hz), YENO (French, 50 Hz) or EPOCHLADY.</td></tr><tr><td>libretro: emuscv</td><td><strong>EMULATION > DISABLE BIOS CHECK</strong></td><td>Accepts a BIOS whose md5 does not match.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="325.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start with emuscv</td><td><code>upd7801g.s01</code> is missing from <code>bios</code>, or its md5 does not match.</td></tr><tr><td>The game does not start with MAME</td><td><code>scv.zip</code> is missing from <code>bios</code>, or it does not match the MAME version.</td></tr><tr><td>The game stays on a selection screen</td><td>Use the console keypad: see <a href="super-cassette-vision.md#console-keypad"><strong>Console keypad</strong></a>.</td></tr></tbody></table>
