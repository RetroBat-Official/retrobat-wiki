---
description: Apple
---

# Apple II

<div align="left"><figure><img src="../../../../.gitbook/assets/image (587).png" alt="" width="424"><figcaption></figcaption></figure></div>

## Overview

The **Apple II** is one of the first personal computers sold in large numbers. Designed by Steve Wozniak, it was released in 1977, followed by the Apple II Plus (1979), the Apple //e (1983, then its "Enhanced" version in 1985) and the //c and //c Plus portables. Production ended in 1993. Its software ships on 5.25-inch floppy disks, read by the Disk II drive.

Its library is huge: **Lode Runner**, **Karateka**, **Prince of Persia**, **Ultima**, **Wizardry**, **Choplifter**, **The Oregon Trail**, **Castle Wolfenstein**, **Conan**, and many recent European demos.

RetroBat offers eight emulators: **AppleWin** (default), **POM2**, **Mednafen**, **BizHawk**, the **applewin**, **pom2** and **mame** libretro cores, and **MAME**.

{% embed url="https://en.wikipedia.org/wiki/Apple_II" %}

## At a glance

<table><thead><tr><th width="215.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\apple2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.nib .do .po .dsk .woz .d13 .2mg .m3u .hdv .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>applewin</td></tr><tr><td><strong>BIOS</strong></td><td>None for AppleWin and the applewin core; POM2 ROMs in <code>bios\pom2</code> (POM2 and pom2 core)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic: Mednafen, applewin and pom2 cores; AppleWin uses the Windows controller; POM2, BizHawk, MAME: PadToKey</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores (pom2 with rewind), BizHawk (managed by RetroBat)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>BizHawk, pom2 core</td></tr><tr><td><strong>Netplay</strong></td><td>mame and pom2 libretro cores</td></tr><tr><td><strong>Optional BIOS</strong></td><td>POM2 Disk II PROMs and mouse card ROM in <code>bios\pom2</code>, Mednafen and BizHawk ROMs, MAME archives in <code>bios</code></td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="169.5">Emulator</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>applewin</strong> (default)</td><td>The reference on Windows: very compatible, built-in ROMs, many screen types.</td><td>Cannot read <code>.zip</code> or <code>.d13</code> files. Save states not managed by RetroBat. Settings stored in the Windows registry.</td></tr><tr><td><strong>pom2</strong></td><td>Recent emulator: //e, //c, //c Plus and PAL (50 Hz) models for European demos, CRT filters, disk turbo, mouse as paddles, next disk in drive 2, disk menu.</td><td>Needs the ROMs in <code>bios\pom2</code>. No save states.</td></tr><tr><td><strong>mednafen</strong></td><td>Apple II, II+ and //e, controller set up automatically.</td><td>Needs its ROMs in <code>bios</code>. Cannot read <code>.zip</code>, <code>.nib</code>, <code>.hdv</code> or <code>.2mg</code> files.</td></tr><tr><td><strong>bizhawk</strong></td><td>Save states managed by RetroBat, RetroAchievements.</td><td>Needs <code>AppleIIe.rom</code> and <code>AppleIIe_DiskII.rom</code>. Keyboard only. Only reads <code>.dsk</code>, <code>.do</code> and <code>.po</code> files.</td></tr><tr><td><strong>libretro: applewin</strong></td><td>AppleWin inside RetroArch: save states, shaders, disk swapping, expansion cards.</td><td>Cannot read <code>.d13</code> files.</td></tr><tr><td><strong>libretro: pom2</strong></td><td>POM2 inside RetroArch: save states, rewind, run-ahead, netplay (keyboard games included), RetroAchievements, disk swapping, reads <code>.zip</code> files.</td><td>Needs the ROMs in <code>bios\pom2</code>.</td></tr><tr><td><strong>libretro: mame</strong>, <strong>mame</strong></td><td>MAME software lists, many expansion cards.</td><td>Need the MAME archives. No automatic controller setup.</td></tr></tbody></table>

## BIOS

**AppleWin** and the **applewin core** have their ROMs built in: nothing to install. The other emulators need their own files, all in `bios`:

<table><thead><tr><th width="184.5">Emulator</th><th width="421">Files</th><th>Folder</th></tr></thead><tbody><tr><td>POM2, pom2 core</td><td>ROM of the chosen machine and of its character generator (see below)</td><td><code>bios\pom2</code></td></tr><tr><td>Mednafen</td><td><code>apple2-asoft-auto.rom</code>, <code>apple2-int-auto.rom</code>, <code>disk2-13boot.rom</code>, <code>disk2-13seq.rom</code>, <code>disk2-16boot.rom</code>, <code>disk2-16seq.rom</code></td><td><code>bios</code></td></tr><tr><td>BizHawk</td><td><code>AppleIIe.rom</code>, <code>AppleIIe_DiskII.rom</code></td><td><code>bios</code></td></tr><tr><td>MAME, mame core</td><td><code>apple2ee.zip</code> and <code>apple2e.zip</code> (Apple //e Enhanced, default model), <code>apple2.zip</code>, <code>apple2p.zip</code>, <code>a2diskiing.zip</code>, <code>d2fdc.zip</code>, <code>votrsc01a.zip</code>; <code>a2cffa2.zip</code> for <code>.hdv</code> hard disks</td><td><code>bios</code></td></tr></tbody></table>

The MAME software lists (`apple2_cass.xml`, `apple2_flop_clcracked.xml`, `apple2_flop_misc.xml`, `apple2_flop_orig.xml`) go in `bios\mame\hash`.

#### POM2 ROMs (POM2 names)

| Machine                      | System ROM                                               | Character ROM                                 |
| ---------------------------- | -------------------------------------------------------- | --------------------------------------------- |
| Apple //e Enhanced (default) | `apple2e.rom`                                            | `apple2e_char.rom`                            |
| Apple ]\[                    | `apple2o.rom` or `apple2.rom`                            | `apple2_char.rom`                             |
| Apple ]\[+                   | `apple2p.rom` or `apple2.rom`                            | `apple2_char.rom`                             |
| Apple //e Unenhanced         | `apple2e_unenh.rom` or `342-0135-b.64.rom`               | `apple2e_char_2k.rom` or `342-0133-a.chr.rom` |
| Apple //c                    | `apple2c-32Kv0.rom`, `apple2c-16K.rom` or `3420033a.256` | `apple2e_char.rom`                            |
| Apple //c Plus               | `apple2cp.rom` or `apple2c-plus.rom`                     | `apple2e_char.rom`                            |

POM2 has its own Disk II PROMs (16 and 13 sectors). The Apple PROMs are optional, and used instead when present: `disk2.rom` and `diskii_p6.rom` (16 sectors), `disk2_13.rom` and `diskii_p6_13.rom` (13 sectors, DOS 3.1 / 3.2).

The mouse card needs `mouse_341-0270-c.bin` (**APPLE MOUSE CARD** option of the pom2 core); `mouse_341-0269.bin` is optional.

* **POM2**: RetroBat copies the ROMs from `bios\pom2` into the POM2 folder, and shows the name of the missing file when the machine or character ROM is not found.
* **pom2 core**: it reads `bios\pom2` directly. With the **AUTOMATIC** machine, it picks the machine a WOZ disk asks for, otherwise the first one whose ROMs are present (//e Enhanced, //e, //c, ]\[+). The drive sounds come from the `floppy_samples` folder (shipped with the core), to put in `bios\pom2`.

## Which game format?

<table><thead><tr><th width="146.5">Format</th><th>Notes</th></tr></thead><tbody><tr><td><strong>.woz</strong></td><td>Faithful copy of the floppy, copy protection included. The safest format for protected games.</td></tr><tr><td><strong>.dsk</strong>, <strong>.do</strong>, <strong>.po</strong></td><td>5.25-inch floppy images (DOS 3.3 or ProDOS order).</td></tr><tr><td><strong>.nib</strong></td><td>"Nibble" 5.25-inch floppy image.</td></tr><tr><td><strong>.d13</strong></td><td>13-sector floppy (DOS 3.1 / 3.2): POM2, Mednafen, MAME.</td></tr><tr><td><strong>.2mg</strong></td><td>5.25 or 3.5-inch floppy, or hard disk, depending on its size: POM2, AppleWin, applewin core, MAME.</td></tr><tr><td><strong>.hdv</strong></td><td>ProDOS hard disk image.</td></tr><tr><td><strong>.m3u</strong></td><td>List of the disks of a multi-disk game.</td></tr><tr><td><strong>.zip</strong></td><td>POM2 (standalone and core) and MAME. A zip of several disks holds the disks of the game, taken in the order of their names (or in the order of its own <code>.m3u</code>).</td></tr></tbody></table>

An emulator that cannot read a format is not offered for the games in that format.

## Controls

### Setup per emulator

The Apple II is mostly played with the keyboard. To play with a controller on an emulator without automatic setup, create a **PadToKey** profile (see the [**PadToKey**](../../../../controllers/pad2key.md) page). The Apple II game port takes a two-button analog joystick, or two paddles.

* **AppleWin**: the first Windows controller acts as the joystick (otherwise the keyboard arrows). **CONTROLS > PLAYER 1 JOYSTICK TYPE** / **PLAYER 2**: joystick, keyboard (arrows or numeric keypad) or mouse.
* **applewin core**: **CONTROLS > PLAYER 1 DEVICE**: controller with the d-pad (default), controller with the analog stick (progressive movement, for paddles), or mouse as paddles. **KEYBOARD TYPE**: ASCII (default) or the machine's original keyboard. **KEYBOARD FOCUS** gives the whole keyboard to the game (Scroll Lock toggles it).
* **pom2 core**: controller set up automatically, see below.
* **Mednafen**: controller set up automatically, SOUTH / EAST = buttons 1 / 2, L1 = paddle resistance selection. **CONTROLS > CONTROLLER TYPE**: joystick (analog stick), gamepad (d-pad) or Atari joystick.
* **POM2**: **CONTROLS > CONTROLLER FOR THE GAME PORT** picks the controller (automatic by default). **MOUSE DRIVES THE PADDLES** for Arkanoid, Breakout and paddle games, **PADDLE MOUSE RANGE**, **STICK DEAD ZONE**. **START** (or **F1**) opens the disk menu.
* **BizHawk**: Apple //e keyboard only.
* **MAME, mame core**: **CONTROLS > JOYSTICK TYPE** (Apple, Sirius / Atari for the Apple II Plus, Gizmo).

### pom2 core

<table><thead><tr><th width="220.25">Apple II</th><th>Controller</th></tr></thead><tbody><tr><td>Joystick</td><td>Left stick or d-pad</td></tr><tr><td>Button 0 / button 1</td><td>SOUTH / EAST</td></tr><tr><td>Return / Escape</td><td>START / SELECT</td></tr><tr><td>Virtual keyboard</td><td>L3</td></tr><tr><td>Next disk</td><td>R3</td></tr></tbody></table>

The second controller is the second joystick (paddles 2 and 3).

* **CONTROLS > PLAYER 1 DEVICE**: Apple II joystick (default), or keyboard (arrows, I J K M or W A S D, with Space and Return) for the games played with the keyboard.
* **CONTROLS > GAME PAD PROFILES** (on by default, with the Apple II joystick): 39 known games get their keys on the controller, read off their manuals. Joystick games keep the stick and buttons.
* **CONTROLS > STICK DEAD ZONE**; **KEYBOARD FOCUS** gives the whole keyboard to the game (Scroll Lock toggles it).

### Hotkeys

#### libretro cores, Mednafen, BizHawk, MAME

RetroBat default hotkeys (save, load, screenshot…). For more details, see the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

#### **AppleWin, POM2**

| Hotkey             | Action |
| ------------------ | ------ |
| **HOTKEY + START** | Quit   |

AppleWin keeps its own keyboard keys: `F11` / `F12` save and load a snapshot (not managed by RetroBat).

## Writing to floppy disks

Many Apple II games save your progress directly on their floppy. RetroBat never changes the files in `roms\apple2`. The **EMULATION > ALLOW GAMES TO WRITE TO DISK IMAGES** option (AppleWin, applewin and pom2 cores, POM2, Mednafen, BizHawk) decides what happens:

<table><thead><tr><th width="292.75">Choice</th><th>Effect</th></tr></thead><tbody><tr><td><strong>NO (READ ONLY)</strong> (default)</td><td>The floppy is write-protected: the game cannot save.</td></tr><tr><td><strong>YES (WORKING COPY IN SAVES)</strong></td><td>The game runs on a copy of the floppy, created on first launch in <code>saves\apple2\&#x3C;emulator></code> and then reused: progress is kept between sessions.</td></tr><tr><td><strong>YES AND RESET THE DISK</strong></td><td>Starts again from the original floppy (the old copy is kept as <code>.bak</code>).</td></tr></tbody></table>

Mednafen and BizHawk keep the changes in their own files instead of a copy of the floppy: the reset sets them aside the same way.

The pom2 core makes its own copies, in `saves\apple2\pom2\disks\<game>\` (`<game>` = name of the `.m3u`, the disk or the zip, without extension). A name with accents or special characters is simplified and followed by a code in brackets; a `.source` file sits next to each copy. With **NO**, every disk is write-protected; **YES AND RESET THE DISK** sets the game's folder aside as `.bak`.

## Folders

| Content                                                 | Folder                                                   |
| ------------------------------------------------------- | -------------------------------------------------------- |
| ROMs (POM2, pom2 core) and `floppy_samples` (pom2 core) | `bios\pom2`                                              |
| ROMs (Mednafen, BizHawk, MAME)                          | `bios`                                                   |
| AppleWin: working copies of the floppies                | `saves\apple2\applewin`                                  |
| AppleWin: configuration                                 | Windows registry (`HKEY_CURRENT_USER\SOFTWARE\AppleWin`) |
| applewin core: working copies of the floppies           | `saves\apple2`                                           |
| applewin core: save states                              | `saves\apple2\libretro.applewin`                         |
| pom2 core: copies of the floppies                       | `saves\apple2\pom2\disks\<game>`                         |
| pom2 core: extracted zips                               | `saves\apple2\pom2\archives`                             |
| pom2 core: save states                                  | `saves\apple2\libretro.pom2`                             |
| POM2: working copies of the floppies                    | `saves\apple2\pom2`                                      |
| POM2: configuration                                     | `emulators\pom2\POM2\state.cfg`                          |
| Mednafen: floppy changes                                | `saves\apple2` (`<game>.<n>.afd.gz`, `<game>.0.ahd.gz`)  |
| BizHawk: floppy changes                                 | `saves\apple2\bizhawk` (`<game>.SaveRAM`)                |
| BizHawk: save states                                    | `saves\apple2\bizhawk\sstates\AppleII`                   |
| MAME software lists                                     | `bios\mame\hash`                                         |

## Guides

### Multi-disk games

Create a `.m3u` file in `roms\apple2`, with one line per floppy, in order:

```
Ultima IV (Disk 1).woz
Ultima IV (Disk 2).woz
```

With POM2 and the pom2 core, a zip of several disks works like a `.m3u`.

* **AppleWin** and **MAME** load the first two floppies in drives 1 and 2.
* **applewin core**: swap disks with the RetroArch hotkeys; **EMULATION > USE BOTH FLOPPY DRIVES** loads the first two in drives 1 and 2, **M3U START DISK** resumes from the last disk used.
* **POM2**: **EMULATION > DISC NUMBER (M3U)** picks the boot disk; **USE BOTH FLOPPY DRIVES** (on by default) puts the next disk in drive 2; the other disks are swapped in the disk menu (**START** or **F1**).
* **pom2 core**: swap disks with the RetroArch hotkeys or **R3**; **EMULATION > USE BOTH FLOPPY DRIVES** (on by default) puts the next disk in drive 2; **DISK SWAP TARGETS DRIVE** picks the drive where the disk is swapped.

### European demos (50 Hz)

Some demos and a few European programs were written for a PAL Apple //e:

* **POM2**: pick a PAL model in **EMULATION > MACHINE TYPE**;
* **applewin and pom2 cores**: set **EMULATION > VIDEO REFRESH RATE** to 50 Hz. With the pom2 core, **AUTOMATIC** picks 50 Hz for the DIX demo.

### Hard disks (.hdv, .2mg)

* AppleWin and the applewin core read `.hdv` files through the slot 7 hard disk controller (enabled by default).
* POM2 and the pom2 core read `.hdv` files and large `.2mg` / `.po` files with no setting.
* With MAME and the mame core, add `a2cffa2.zip` to `bios` and choose **EMULATION > FORCE MEDIA TYPE > Hard Drive Image**: RetroBat then installs the CFFA 2.0 card in slot 7.

### Netplay (pom2 core)

Both players need the same games and the same options. For keyboard games, RetroBat switches the keyboard to netplay mode (QWERTY layout during the game). The mouse (AppleMouse card) also goes through netplay.

⚠ The player who joins gets the host's disks in their own copies (`saves\apple2\pom2\disks\<game>`). To keep your progress, copy this folder somewhere else before joining a game.

### Other useful options

| Option                                                                                                 | Effect                                                                                                   |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| **EMULATION > MACHINE TYPE**                                                                           | Apple II model (AppleWin, applewin and pom2 cores, POM2).                                                |
| **EMULATION > AUXILIARY MEMORY (RAMWORKS)**                                                            | Memory card of the //e, for the few programs that need more than 64 KB (POM2, pom2 core).                |
| **VISUAL RENDERING > SCREEN TYPE**                                                                     | RGB color, composite (period color bleeding), TV, or green / amber / white monochrome monitor.           |
| **VISUAL RENDERING > SCANLINES** (applewin core), **CRT EFFECTS** (POM2)                               | Look of a cathode-ray tube.                                                                              |
| **EXPANSION SLOTS > SLOT 4** (applewin core), **SLOT 4 SOUND CARD** (POM2), **SOUND CARD** (pom2 core) | Mockingboard sound card (default), Phasor, mouse card…                                                   |
| **EXPANSION SLOTS > APPLE MOUSE CARD** (pom2 core)                                                     | AppleMouse card in slot 4, for Apple II DeskTop and the mouse programs (the //c has its mouse built in). |
| **EMULATION > DISK TURBO** (POM2, pom2 core)                                                           | Much faster loading.                                                                                     |
| **EMULATION > CHARACTER ROM** (POM2)                                                                   | French, British, German… character set.                                                                  |
| **AUDIO > FLOPPY DRIVE SOUNDS** (pom2 core), **DISABLE FLOPPY DRIVE SOUNDS** (POM2)                    | Mechanical noise of the drives.                                                                          |

## Known issues

| Issue                                                      | Solution                                                                                |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| The game shows a write error or does not keep progress     | Enable **EMULATION > ALLOW GAMES TO WRITE TO DISK IMAGES**.                             |
| A `.zip` does not start with AppleWin, Mednafen or BizHawk | These emulators cannot read archives: unzip the game, or use POM2 (standalone or core). |
| POM2 says "Missing POM2 ROM"                               | Add the listed machine or character ROM to `bios\pom2`.                                 |
| pom2 core: no drive sounds                                 | Copy the `floppy_samples` folder to `bios\pom2`.                                        |
| A protected game does not boot                             | Use the `.woz` version of the game.                                                     |
| The game does not react to the controller                  | Create a PadToKey profile, or check the emulator's joystick type.                       |
