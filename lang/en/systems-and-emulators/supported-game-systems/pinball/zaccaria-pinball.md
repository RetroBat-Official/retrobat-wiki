# Zaccaria Pinball

<div align="left"><figure><img src="../../../.gitbook/assets/image (911).png" alt="" width="298"><figcaption></figcaption></figure></div>

## Overview

**Zaccaria Pinball** (Magic Pixel, 2016) recreates in 3D the pinball machines of **Zaccaria**, an Italian maker of pinball and arcade machines in the 1970s and 1980s. The game is free on Steam; tables are bought one by one, often in several versions (original, Retro, Deluxe, remake of the year).

{% embed url="https://store.steampowered.com/app/444930/Zaccaria_Pinball/" %}

{% embed url="https://en.wikipedia.org/wiki/Zaccaria_(company)" %}

## At a glance

<table><thead><tr><th width="247.75"></th><th></th></tr></thead><tbody><tr><td><strong>Tables folder</strong></td><td><code>roms\zaccariapinball</code></td></tr><tr><td><strong>Extensions</strong></td><td>.table</td></tr><tr><td><strong>Default emulator</strong></td><td>zaccariapinball (steam version)</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>By the game (not changed by RetroBat)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

The `zaccariapinball` emulator has two versions (core):

<table><thead><tr><th width="153.25">Version</th><th width="343.25">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>steam</strong> (default)</td><td>The game installed with Steam is started by Steam, directly on the chosen table.</td><td>Steam must be installed, with the game.</td></tr><tr><td><strong>nonsteam</strong></td><td>Starts the game executable directly, without Steam.</td><td>The game must be in <code>emulators\zaccariapinball</code> (<code>ZaccariaPinball.exe</code>).</td></tr></tbody></table>

## BIOS

No BIOS needed.

## Adding tables

Each table is an empty `.table` file placed in `roms\zaccariapinball`, named exactly like the table: for example `Robot.table`. To create it, make an empty text file, then rename it with the `.table` extension (file extensions must be visible in Windows File Explorer).

<div align="left"><figure><img src="../../../.gitbook/assets/image (912).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="warning" %}
The name respects upper case, spaces and punctuation: with a different name, the game does not open on the table. Only the tables you own start.
{% endhint %}

<details>

<summary>Table names</summary>

* `Aerobatics`
* `Aerobatics Retro`
* `Aliens`
* `Beast Master`
* `Blackbelt`
* `Blackbelt 2018`
* `Blackbelt Retro`
* `Caveman`
* `Cine Star`
* `Cine Star Deluxe`
* `Circus`
* `Circus 2017`
* `Circus Retro`
* `Clown`
* `Clown 2019`
* `Clown Retro`
* `Combat`
* `Combat 2017`
* `Combat Deluxe`
* `Combat Retro`
* `Devil Riders`
* `Devil Riders 2019`
* `Devil Riders Retro`
* `Earth Wind Fire`
* `Earth Wind Fire 2017`
* `Earth Wind Fire Retro`
* `Farfalla`
* `Farfalla 2017`
* `Farfalla Deluxe`
* `Farfalla Retro`
* `Fire Mountain`
* `Fire Mountain 2019`
* `Fire Mountain Retro`
* `Firefighter`
* `Future World`
* `Future World 2018`
* `Granada`
* `Hippie`
* `Hot Wheels`
* `Hot Wheels 2017`
* `Hot Wheels Retro`
* `House of Diamonds`
* `House of Diamonds 2017`
* `House of Diamonds Deluxe`
* `House of Diamonds Retro`
* `Locomotion`
* `Locomotion 2018`
* `Locomotion Retro`
* `Lucky Fruit`
* `Magic Castle`
* `Magic Castle 2017`
* `Magic Castle Retro`
* `Mexico '86`
* `Mexico '86 Retro`
* `Moon Flight`
* `Mystic Star`
* `Mystic Star Retro`
* `Nautilus`
* `Nautilus 2018`
* `Nautilus Retro`
* `Pinball Champ`
* `Pinball Champ '82`
* `Pinball Champ 2018`
* `Pinball Champ Retro`
* `Pool Champion`
* `Pool Champion 2018`
* `Pool Champion Deluxe`
* `POSTAL Redux SS`
* `POSTAL Redux Deluxe`
* `POSTAL Redux Remake`
* `POSTAL Redux Retro`
* `POSTAL 2 SS`
* `POSTAL 2 Deluxe`
* `POSTAL 2 Remake`
* `POSTAL 2 Retro`
* `Red Show`
* `Red Show Deluxe`
* `Robot`
* `Robot 2018`
* `Robot Deluxe`
* `Robot Retro`
* `Shooting The Rapids`
* `Shooting The Rapids 2016`
* `Shooting The Rapids Retro`
* `Soccer Kings`
* `Soccer Kings Retro`
* `Space Shuttle`
* `Space Shuttle 2016`
* `Space Shuttle Deluxe`
* `Space Shuttle Retro`
* `Speed King`
* `Spooky`
* `Spooky 2017`
* `Spooky Deluxe`
* `Spooky Retro`
* `Star God`
* `Star God 2019`
* `Star God Retro`
* `Star's Phoenix`
* `Star's Phoenix 2018`
* `Strike`
* `Strike Deluxe`
* `Supersonic`
* `Supersonic Retro`
* `The Mummy`
* `Time Machine`
* `Time Machine 2019`
* `Time Machine Retro`
* `Top Hand`
* `Tropical`
* `Tropical 2019`
* `Universe`
* `Universe Deluxe`
* `Universe Retro`
* `Voyager`
* `Winter Sports`
* `Winter Sports 2018`
* `Wizard`
* `Wood's Queen`
* `Wood's Queen 2019`
* `Zankor`
* `Zankor Deluxe`
* `Zankor 2017`
* `Zankor Retro`
* `Zombie`
* `Zombie Invasion`

</details>

## Controls

The game handles the controller itself (XInput controller recommended): RetroBat does not change its settings. Controls can be changed in the game options.

| Action               | Controller                 | Keyboard                                         |
| -------------------- | -------------------------- | ------------------------------------------------ |
| Left flipper         | L1 or L2                   | Left SHIFT                                       |
| Right flipper        | R1 or R2                   | Right SHIFT                                      |
| Launch the ball      | SOUTH, or right stick down | Enter                                            |
| Nudge the table      | D-pad or left stick        | Left CTRL (left), right CTRL (right), Space (up) |
| Change camera        |                            | C                                                |
| Camera positions     |                            | 1 to 7                                           |
| Score panel position |                            | D                                                |
| Interface size       |                            | F                                                |

## Hotkeys

<table><thead><tr><th width="242.75">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Quit the game</td><td>HOTKEY + START</td></tr></tbody></table>

The Game Control Center is not available for this system.

## Useful options

In the advanced system or game settings:

* **EMULATION > NUMBER OF PLAYERS**: 1 (default) to 4.
* **EMULATION > GAME MODE**: CLASSIC ARCADE (default), CLASSIC SIMULATION, CLASSIC USER or 90 SECONDS.
* **EMULATION > KILL LAUNCHER WHEN EXIT**: closes Steam when quitting the game (steam version).
* **VIDEO > VIDEO MODE**: Windows resolution during the game.
* **VIDEO > ROTATE SCREEN**: LEFT or RIGHT, for a vertical screen (pinball cabinet).

## Folders

<table><thead><tr><th width="264">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Tables</td><td><code>roms\zaccariapinball</code></td></tr><tr><td>Game (nonsteam version)</td><td><code>emulators\zaccariapinball</code></td></tr><tr><td>Saves, scores, settings</td><td>Handled by the game (and by Steam)</td></tr></tbody></table>

## Known issues

| Problem                                              | Solution                                                                                                                               |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| The game opens on its menu, without the table        | The `.table` file name is not exactly the one in the list, or you do not own the table.                                                |
| Back to EmulationStation while the game still starts | With the steam version, RetroBat waits about 40 seconds for the game. If Steam takes longer (update, first launch), start Steam first. |
| The game does not start (nonsteam version)           | `ZaccariaPinball.exe` is not in `emulators\zaccariapinball`.                                                                           |
| The game does not start (steam version)              | Steam is not installed, or the game is not installed in Steam.                                                                         |
