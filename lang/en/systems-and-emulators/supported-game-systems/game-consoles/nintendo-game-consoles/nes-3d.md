---
description: Nintendo / GeoStudio
---

# NES 3D

![](../../../../.gitbook/assets/3dsen.png)

## Overview

**3DSen** (Geod Studio) is a NES emulator that shows the games in 3D: every background and sprite gets volume, with an adjustable camera and lighting effects. Each game needs a 3D profile made by the author: only a list of games is compatible, each one identified by a number (ID).

{% embed url="https://geod.itch.io/3dsenpc" %}

{% hint style="warning" %}
3DSen is paid software: it is not provided with RetroBat.
{% endhint %}

## At a glance

<table><thead><tr><th width="254"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\nes3d</code></td></tr><tr><td><strong>Extensions</strong></td><td>.3dsen</td></tr><tr><td><strong>Default emulator</strong></td><td>3dsen</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>No, done in 3DSen</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="150.25">Emulator</th><th width="144.5">For whom?</th><th width="178.5">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>3dsen</strong> (default)</td><td>3DSen owners</td><td>NES games in 3D.</td><td>Paid software, limited game list, controllers set up in 3DSen.</td></tr></tbody></table>

## Installation

1. Buy 3DSen and install it in the RetroBat `emulators\3dsen` folder.
2. Install the NES 3D system from the RetroBat store.
3. Put the NES ROMs of the compatible games in `roms\nes`.
4. Create one `.3dsen` file per game in `roms\nes3d` (see [**Which game format?**](nes-3d.md#which-game-format)).
5. Link each game to its ROM in 3DSen (see [**Link the games to their ROM**](nes-3d.md#link-the-games-to-their-rom)).

## BIOS

No BIOS is needed.

## Which game format?

A NES 3D game is a `.3dsen` text file in `roms\nes3d`. It holds two lines:

1. the path of the 3DSen executable, from the `emulators` folder;
2. the game ID in 3DSen (see [**Compatible games**](nes-3d.md#compatible-games)).

Example for Super Mario Bros. (ID 37), `Super Mario Bros.3dsen`:

```
\3dsen\3dSen.exe
-id=37
```

<div align="left"><figure><img src="../../../../.gitbook/assets/image (869).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="info" %}
The RetroBat team prepared a pack of `.3dsen` files for every compatible game (as of 10/01/2022), and a JSON file that links each ID to its ROM (No-Intro set names). It is available in the **Downloads** section of the RetroBat website.
{% endhint %}

## Controls

RetroBat does not set up the 3DSen controllers: set them once in the 3DSen options. The controls are the NES ones.

| Hotkey         | Action                             |
| -------------- | ---------------------------------- |
| HOTKEY + START | Quit 3DSen and go back to RetroBat |

## Folders

<table><thead><tr><th width="310.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>3DSen executable</td><td><code>emulators\3dsen</code></td></tr><tr><td>Game NES ROMs</td><td><code>roms\nes</code></td></tr><tr><td>Links between IDs and ROMs (<code>rom.json</code>)</td><td><code>%USERPROFILE%\AppData\LocalLow\Geod Studio\3dSen</code></td></tr></tbody></table>

## Guides

### Link the games to their ROM

3DSen needs to know which ROM matches each ID. This link is made once, in 3DSen:

1. Start 3DSen from the `emulators\3dsen` folder.
2. Double-click a game in the list.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (868).png" alt=""><figcaption></figcaption></figure></div>

3. Choose the game's ROM in `roms\nes`.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (867).png" alt=""><figcaption></figcaption></figure></div>

### Compatible games

| ID | Game                            |
| -- | ------------------------------- |
| 1  | Arkanoid                        |
| 2  | Balloon Fight                   |
| 3  | Batman                          |
| 4  | Battle Kid                      |
| 5  | Battle City                     |
| 6  | Bomberman                       |
| 7  | Castlevania                     |
| 8  | Circus Charlie                  |
| 9  | Contra                          |
| 10 | Digdug                          |
| 11 | Donkey Kong                     |
| 12 | Donkey Kong 3                   |
| 13 | Donkey Kong Jr                  |
| 14 | Dr Mario                        |
| 15 | Duck Hunt                       |
| 16 | Elevator Action                 |
| 17 | Excitebike                      |
| 18 | Galaga                          |
| 19 | Gyromite                        |
| 20 | Hogan's Alley                   |
| 21 | Ice Climber                     |
| 22 | Journey To Silius               |
| 23 | Shadow Of Ninja / Kage          |
| 24 | Kungfu / Spartan X              |
| 25 | Legacy Of The Wizard            |
| 26 | Legend Of Kage                  |
| 27 | Lode Runner                     |
| 28 | Mappy                           |
| 29 | Mario Bros.                     |
| 30 | Mega Man 1                      |
| 31 | Mega Man 2                      |
| 32 | Metroid                         |
| 33 | Pacman                          |
| 34 | Popeye                          |
| 35 | Road Fighter                    |
| 36 | Super Bat Puncher               |
| 37 | Super Mario Bros.               |
| 38 | Tetris - Nintendo               |
| 39 | Tetris - Tengen                 |
| 40 | Urban Champion                  |
| 41 | Wrecking Crew                   |
| 42 | Yie Ar Kungfu                   |
| 43 | Bubble Bobble                   |
| 44 | Wild Gun Man                    |
| 45 | Legend Of Zelda                 |
| 46 | Zooming Secretary               |
| 47 | 2D Mode                         |
| 48 | City Connection                 |
| 49 | Micro Mages                     |
| 50 | TwinBee                         |
| 51 | Pinball                         |
| 52 | Flappy Bird                     |
| 53 | Flappy Bird FPV                 |
| 54 | Shatterhand                     |
| 55 | Super Mario Bro. 3              |
| 56 | Goonies                         |
| 57 | Pooyan                          |
| 58 | Chip & Dale Rescue Ranger       |
| 59 | Duck Tales                      |
| 60 | Adventures of Lolo              |
| 61 | Antarctic Adventure             |
| 62 | Clu Clu Land                    |
| 63 | Spy Hunter                      |
| 64 | Mega Man 3                      |
| 65 | Ghosts N Goblins                |
| 66 | Adventures Of Lolo 2            |
| 67 | Adventures Of Lolo 3            |
| 68 | Duck Tales 2                    |
| 69 | Adventure Island                |
| 70 | Snow Brothers                   |
| 71 | Jackie Chan's Action KungFu     |
| 72 | Depths                          |
| 73 | Zelda II: The Adventure of Link |
| 74 | Castlevania II: Simon's Quest   |
| 75 | Solomon's Key                   |
| 76 | Fire 'n Ice                     |
| 77 | Final Fantasy                   |
| 78 | Dragon Warrior I                |
| 79 | Dragon Warrior II               |
| 80 | Felix the Cat                   |
| 81 | Gradius                         |
| 82 | Burger Time                     |
| 83 | Life Force                      |
| 84 | Ninja Gaiden III                |
| 85 | Blaster Master                  |
| 86 | Super Spike V'Ball              |

## Known issues

<table><thead><tr><th width="256.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Nothing starts</td><td>3DSen is not in <code>emulators\3dsen</code>, or the first line of the <code>.3dsen</code> does not match the executable name.</td></tr><tr><td>3DSen opens on its game list</td><td>The game is not linked to its ROM: see <a href="nes-3d.md#link-the-games-to-their-rom"><strong>Link the games to their ROM</strong></a>.</td></tr><tr><td>The controller does nothing</td><td>Set up the controller in the 3DSen options.</td></tr></tbody></table>

