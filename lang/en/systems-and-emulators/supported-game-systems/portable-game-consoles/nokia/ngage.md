---
description: Nokia
---

# N-Gage & Symbian

<div align="left"><figure><img src="../../../../.gitbook/assets/image (882).png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **N-Gage** (Nokia, 2003) is both a mobile phone and a handheld console. It runs Symbian (S60) and reads its games from MMC memory cards. A revised model, the **N-Gage QD**, came out in 2004. About sixty games were released, including Tony Hawk's Pro Skater, Rayman 3, Splinter Cell and Pandemonium!.

The **EKA2L1** emulator emulates Symbian phones: besides N-Gage games, it also runs games and apps from other Nokia phones (N70, N95, 5230…). Hence the system name in RetroBat: **N-Gage & Symbian**.

{% embed url="https://en.wikipedia.org/wiki/N-Gage_(device)" %}

## At a glance

<table><thead><tr><th width="227.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\ngage</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ngage .symbian</td></tr><tr><td><strong>Default emulator</strong></td><td>eka2l1</td></tr><tr><td><strong>BIOS</strong></td><td>Phone firmware (N-Gage <code>SYM.ROM</code>), to install in the emulator</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic (player 1)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

A single emulator: **EKA2L1**, a standalone Symbian phone emulator.

## BIOS

EKA2L1 needs the firmware of each emulated phone. RetroBat does not provide it. It must be **installed in the emulator** before launching a game (see [**Guides**](ngage.md#installing-the-n-gage-firmware)). Once installed, EKA2L1 stores it in `bios\eka2l1\data\roms`.

<table><thead><tr><th width="100.25">File</th><th>Folder</th><th>Phone</th><th>Used by</th></tr></thead><tbody><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\NEM-4</code></td><td>N-Gage (S60v1) (64a95a4a884cf4cc15a566b856603193)</td><td>N-Gage games (required)</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RH-29</code></td><td>N-Gage QD (S60v1)</td><td>Optional</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-84</code></td><td>N70 (S60v2)</td><td>Optional</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-320</code></td><td>N95 (S60v3)</td><td>Optional</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-409</code></td><td>XpressMusic 5320d-1 (S60v3)</td><td>Optional</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-588</code></td><td>5230 (S60v5)</td><td>Optional</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RAE-6</code></td><td>9300 (S80)</td><td>Optional</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-707</code></td><td>X7-00 (Belle)</td><td>Optional</td></tr></tbody></table>

RetroBat checks that the N-Gage firmware is present.

## Which game format?

<table><thead><tr><th width="134">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.ngage</strong></td><td>Folder of an N-Gage game (copy of the MMC card, with its <code>System\Apps</code> subfolder), renamed to end with <code>.ngage</code>. RetroBat mounts it as a memory card and starts the game.</td></tr><tr><td><strong>.symbian</strong></td><td>Text file holding the name of an app already installed in EKA2L1. Used for other Symbian games.</td></tr></tbody></table>

## Controls

RetroBat sets up player 1's controller automatically.

<table><thead><tr><th width="237.75">RetroBat controller</th><th>N-Gage</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>4</td></tr><tr><td>EAST</td><td>5</td></tr><tr><td>WEST</td><td>1</td></tr><tr><td>NORTH</td><td>2</td></tr><tr><td>L1</td><td>3</td></tr><tr><td>R1</td><td>6</td></tr><tr><td>L2</td><td>Star (*)</td></tr><tr><td>R2</td><td>Hash (#)</td></tr><tr><td>Right stick</td><td>Up: 0, left: 7, down: 8, right: 9</td></tr><tr><td>L3</td><td>Middle softkey</td></tr><tr><td>SELECT</td><td>Left softkey</td></tr><tr><td>START</td><td>Right softkey</td></tr></tbody></table>

The green key (call) is on the **F3** keyboard key, the red key (end call) on **F4**.

### Hotkeys

EKA2L1 uses the common RetroBat hotkeys (**HOTKEY + START** to quit). See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="341.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\ngage</code></td></tr><tr><td>Emulator data (installed phones, phone memory, memory card, game saves)</td><td><code>bios\eka2l1\data</code></td></tr><tr><td>Apps installed in the emulator</td><td><code>bios\eka2l1\data\drives\e</code></td></tr><tr><td>Emulator configuration</td><td><code>emulators\eka2l1\config.yml</code></td></tr></tbody></table>

## Guides

### Installing the N-Gage firmware

To do once, before the first game. You need a copy of the N-Gage firmware (`SYM.ROM`, NEM-4).

1. Copy `SYM.ROM` to `bios\eka2l1\data\roms\NEM-4`.
2. Launch EKA2L1 from the RetroBat menu.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (894).png" alt=""><figcaption></figcaption></figure></div>

3. Choose **File > Install > Device**.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (893).png" alt=""><figcaption></figcaption></figure></div>

4. Select the `SYM.ROM` file from the `bios\eka2l1\data\roms\NEM-4` folder.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (892).png" alt=""><figcaption></figcaption></figure></div>

5. Click **Install**, then quit the emulator.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (891).png" alt=""><figcaption></figcaption></figure></div>

The emulator data folder (`bios\eka2l1\data`) is already set by RetroBat. Other phones install the same way, with their own firmware. For S60v3 and newer phones, EKA2L1 also asks for the firmware package (`.rpkg`).

### Adding an N-Gage game

1. Copy the game folder (the one holding `System\Apps`) to `roms\ngage`.
2. Rename it so that it ends with `.ngage`, for example `Rayman 3.ngage`. Without this extension, RetroBat does not see it.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (890).png" alt=""><figcaption></figcaption></figure></div>

3. Update the game list.

### Adding another Symbian game

These games are first installed in EKA2L1. An installed game is only visible on the phone it was installed for.

1. Launch EKA2L1 from the RetroBat menu, choose the phone, then install the game (`.sis` or `.sisx` file).

<div align="left"><figure><img src="../../../../.gitbook/assets/image (889).png" alt=""><figcaption></figcaption></figure></div>

2. Write down the **Application Name** in the EKA2L1 app list.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (888).png" alt=""><figcaption><p>Here, the app name is "cakarting".</p></figcaption></figure></div>

3. Create a text file in `roms\ngage`, write this exact name in it, then give it the `.symbian` extension (for example `My game.symbian`).

<div align="left"><figure><img src="../../../../.gitbook/assets/image (887).png" alt=""><figcaption></figcaption></figure></div>

4. In the game's advanced options, set **EMULATION > SYMBIAN DEVICE** to the phone the game is installed on.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (886).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="warning" %}
The app name is sometimes different from the title shown under its icon in the emulator. In that case, look for it in the `bios\eka2l1\data\drives\e` folder.
{% endhint %}

### Other useful options

<table><thead><tr><th width="305.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>EMULATION > SYMBIAN DEVICE</strong></td><td>Emulated phone. N-Gage (NEM-4) by default. Its firmware must be installed.</td></tr><tr><td><strong>OUTPUT SCALING</strong></td><td>Picture enlargement (4x by default) or stretch to screen. <code>.ngage</code> games only.</td></tr><tr><td><strong>VIDEO > ROTATE SCREEN</strong></td><td>Rotates the picture. <code>.ngage</code> games only.</td></tr><tr><td><strong>VISUAL RENDERING > VIDEO FILTER</strong></td><td>Filter applied to the picture (xBR, CRT, LCD…). <code>.ngage</code> games only.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="324">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td>The firmware of the phone chosen in <strong>SYMBIAN DEVICE</strong> is not installed in EKA2L1.</td></tr><tr><td>An N-Gage game does not show</td><td>The folder name must end with <code>.ngage</code>.</td></tr><tr><td>A <code>.symbian</code> game does not start</td><td>The name in the file does not match the app, or the game is installed on another phone than the one chosen.</td></tr><tr><td>Scaling, rotation or filter has no effect</td><td>These options only apply to <code>.ngage</code> games.</td></tr><tr><td>No green or red key on the controller</td><td>They are on the <strong>F3</strong> and <strong>F4</strong> keyboard keys.</td></tr></tbody></table>
