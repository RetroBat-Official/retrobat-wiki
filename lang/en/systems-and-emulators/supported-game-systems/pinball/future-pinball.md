# Future Pinball

<div align="left"><figure><img src="../../../.gitbook/assets/image (908).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

**Future Pinball** is a free program to build and play 3D pinball tables, on Windows. Its development has stopped, but the community has made hundreds of tables, recreations of real machines or original designs.

**BAM** (Better Arcade Mode) is a community extension of Future Pinball: it improves the display and the cabinet mode. In RetroBat, tables start through BAM when it is present.

{% embed url="https://en.wikipedia.org/wiki/Future_Pinball" %}

{% embed url="https://futurepinball.com/" %}

## At a glance

<table><thead><tr><th width="267.75"></th><th></th></tr></thead><tbody><tr><td><strong>Tables folder</strong></td><td><code>roms\fpinball</code></td></tr><tr><td><strong>Extensions</strong></td><td>.fpt .zip .7z .rar</td></tr><tr><td><strong>Default emulator</strong></td><td>fpinball (bam version)</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, player 1</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

The `fpinball` emulator has two versions (core):

<table><thead><tr><th width="147">Version</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>bam</strong> (default)</td><td>Starts the table through BAM: better display, screenshots in the RetroBat <code>screenshots</code> folder.</td><td>Needs BAM in <code>emulators\fpinball\BAM</code>. Without BAM, RetroBat starts Future Pinball directly.</td></tr><tr><td><strong>fpinball</strong></td><td>Starts Future Pinball directly.</td><td>No BAM additions.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="162.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.fpt</strong></td><td>The Future Pinball table.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong>, <strong>.rar</strong></td><td>The table and its files in an archive, unpacked at launch. RetroBat starts the first <code>.fpt</code> found.</td></tr></tbody></table>

Some tables only need their `.fpt` file: put it directly in `roms\fpinball`. Others need extra files (fonts, music, textures as `.fpl`…): put the table and its files in a subfolder.

```
roms\
└─ fpinball\
   └─ 24 (Stern) (2009) (Collectors Edition) (1.01)\
      ├─ 24 (Stern) (2009) (Collectors Edition) (1.01).fpt
      ├─ 24fonts.fpl
      └─ 24textures.fpl
```

## Controls

RetroBat sets up player 1's controller in Future Pinball (DirectInput driver). Future Pinball does not know the controller buttons directly: RetroBat finds them with the `system\tools\gamecontrollerdb.txt` file. A controller missing from this file may be set up badly.

<table><thead><tr><th width="205.25">RetroBat controller</th><th>Future Pinball</th></tr></thead><tbody><tr><td>L1</td><td>Left flipper</td></tr><tr><td>R1</td><td>Right flipper</td></tr><tr><td>SOUTH</td><td>Launch the ball</td></tr><tr><td>EAST</td><td>Change camera</td></tr><tr><td>WEST</td><td>Pause, high scores</td></tr><tr><td>NORTH</td><td>Change display (HUD, DMD)</td></tr><tr><td>L3</td><td>Look at the backglass</td></tr><tr><td>R3</td><td>Quit Future Pinball</td></tr><tr><td>START</td><td>Start a game</td></tr><tr><td>SELECT</td><td>Insert a coin</td></tr></tbody></table>

RetroBat does not set up nudging on the controller: use the keyboard, with the Future Pinball keys.

### Hotkeys

<table><thead><tr><th width="219">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Quit the game</td><td>HOTKEY + START</td></tr><tr><td>Screenshot</td><td>HOTKEY + R3</td></tr></tbody></table>

## Useful options

In the advanced system or game settings:

* **GAME ASPECT RATIO**: 16/9 (default) or 4/3.
* **VERTICAL SYNC**: on by default.
* **VIDEO > CAMERA**: view at start (FULL TABLE, SCROLLING, LOW ANGLE, FIXED VIEW).
* **VIDEO > CAMERA FOLLOWS THE BALL**.
* **VIDEO > TATE MODE**: for a vertical screen (pinball cabinet). The picture is rotated if Windows is in landscape; if Windows is already in portrait, it is not rotated a second time.
* **VIDEO > VIDEO MODE**, **FORCE FULLSCREEN**, **MONITOR INDEX**: resolution, fullscreen, playfield screen.
* **VISUAL RENDERING > PRESET**: graphics quality MAX (default), MEDIUM or MIN, for a low-end PC.
* **VISUAL RENDERING > TEXTURE FILTERING**, **ANISOTROPIC FILTERING**, **ANTI-ALIASING**: fine picture settings.
* **VISUAL RENDERING > HIDE GAME ROOM**, **HIDE ORNAMENTS**: removes the scenery around the pinball.
* **AUTOCONFIGURE CONTROLLERS** (general settings): when off, RetroBat keeps the controller settings made in Future Pinball.

### DMD

A DMD is the dot-matrix display of recent pinball machines. The **DMD** submenu shows the table DMD on a separate screen or display, with **dmdext**:

* **USE EXTERNAL DMD**: starts dmdext with the table. Needs `dmdext.exe` and `DmdDevice.ini` in `emulators\fpinball`.
* **ENABLE VIRTUAL DMD**: DMD in a window (on by default with USE EXTERNAL DMD).
* **ENABLE ZEDMD**, **ENABLE PIXELCADE**, **ENABLE PIN2DMD**: real DMD displays of these brands.

## Folders

<table><thead><tr><th width="266.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Tables</td><td><code>roms\fpinball</code></td></tr><tr><td>Future Pinball</td><td><code>emulators\fpinball</code></td></tr><tr><td>BAM</td><td><code>emulators\fpinball\BAM</code></td></tr><tr><td>Screenshots (bam version)</td><td><code>screenshots</code></td></tr><tr><td>Settings</td><td>Windows registry (<code>HKEY_CURRENT_USER\Software\Future Pinball</code>), rewritten by RetroBat at each launch</td></tr></tbody></table>

## Known issues

| Problem                                                                                                                           | Solution                                                                                                                                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows asks permission to run Future Pinball as administrator                                                                    | Normal at first launch, or after moving RetroBat: Future Pinball must register its components in Windows. Accept; the question does not come back afterwards.                                                                             |
| <p>Error message when starting a table, despite the permission<br><img src="../../../.gitbook/assets/image (909).png" alt=""></p> | <p>Open <code>emulators\fpinball</code>, right-click <code>Future Pinball.exe</code> > <strong>Run as administrator</strong>, then quit and start again from RetroBat.<br><img src="../../../.gitbook/assets/image (910).png" alt=""></p> |
| "Future Pinball requires developper mode enabled in Windows settings" message                                                     | With a controller plugged in, RetroBat shows it when Windows developer mode is off. Turn on **Developer Mode** in **For developers** (Windows Settings).                                                                                  |
| The table does not start, or textures are missing                                                                                 | The table needs extra files: put it with its files in a subfolder (see [**Which game format?**](future-pinball.md#which-game-format)).                                                                                                    |
| The controller does not work, or badly                                                                                            | It is not in `gamecontrollerdb.txt`. Set it up in Future Pinball, and turn **AUTOCONFIGURE CONTROLLERS** off.                                                                                                                             |
| Pause and display change swapped (WEST / NORTH)                                                                                   | Happens with a controller missing from `gamecontrollerdb.txt`.                                                                                                                                                                            |
