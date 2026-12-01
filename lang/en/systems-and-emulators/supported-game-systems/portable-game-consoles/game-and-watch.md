---
description: G&W
---

# Game & Watch

<div align="left"><figure><img src="../../../.gitbook/assets/image (792).png" alt=""><figcaption></figcaption></figure></div>

## Presentation

**Game & Watch** are Nintendo's handheld electronic games, released from 1980 to 1991. Designed by Gunpei Yokoi, they show fixed figures on a liquid crystal display (LCD) and also work as a clock and an alarm, hence their name. Each unit holds a single game, with two difficulty levels: **Game A** and **Game B**.

About sixty models came out, in several formats: Silver and Gold, Wide Screen, Multi Screen (two screens, the ancestor of the Nintendo DS), Table Top, Panorama, Micro Vs. System… Among the best known: Ball, Fire, Octopus, Parachute, Oil Panic, Donkey Kong, Donkey Kong Jr., Mario Bros., Zelda. The directional pad, invented for Donkey Kong (1982), was then used on every Nintendo controller.

{% embed url="https://en.wikipedia.org/wiki/Game_%26_Watch" %}

## At a glance

<table><thead><tr><th width="250.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\gameandwatch</code></td></tr><tr><td><strong>Extensions</strong></td><td>.mgw .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: gw</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller configuration</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys; not with libretro: gw</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator to choose?

The two kinds of emulators do not use the same files: an `.mgw` game only works with **libretro: gw**, a MAME game (`.zip`) only with MAME.

<table><thead><tr><th width="159.25">Emulator</th><th width="132.75">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: gw</strong> (default)</td><td>Everyone</td><td>Ready-to-play simulators: the unit's artwork included, controller menu for Game A / Game B / Time, screen zoom. Also plays LCD games from other brands.</td><td>About sixty games only (<code>.mgw</code> files). No save states, no netplay.</td></tr><tr><td><strong>libretro: mame</strong></td><td>Full collection</td><td>Emulates the real chip of each game: every Game &#x26; Watch. Save states, netplay.</td><td>MAME romsets, plus an artwork file to add to get the background.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Same games as libretro: mame, with standalone MAME.</td><td>Save states with hotkeys. Game B and Time on the keyboard.</td></tr></tbody></table>

**If in doubt, keep libretro: gw** for the games it knows, and use MAME for the others.

Other LCD games (Tiger, Konami, Bandai…) as MAME romsets rather go in the **LCD Games** system. For more details, see the [**LCD Games**](lcd-games.md) page.

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="108.25">Format</th><th width="127.75">Emulator</th><th>Description</th></tr></thead><tbody><tr><td><strong>.mgw</strong></td><td>libretro: gw</td><td>Simulator of a game (based on MADrigal's). The games are in the "Handheld Electronic Game" pack of the libretro buildbot (<code>assets/cores/HandheldElectronicGame</code> folder).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>MAME</td><td>MAME romset of the game (for example <code>gnw_dkong.zip</code>). A compressed <code>.mgw</code> also works with libretro: gw.</td></tr></tbody></table>

<details>

<summary>Games of the libretro: gw pack</summary>

```
Armor Battle
Banana (Time & Fun)
Baseball (Explorer Time & Fun)
Bomb Fight (Mini Time & Fun)
Caccia al Ladro (Mini Time & Fun)
Cessate il Fuoco (Mini Time & Fun)
Chicky Woggy (Arcade Time & Fun)
Chicky Woggy (Electronic Tini-Arcade)
Condor (Time & Fun)
Crazy Chewy (Electronic Tini-Arcade)
Defendo (Explorer Time & Fun)
Donkey Angler (LCD Card Game)
Donkey Kong
Donkey Kong (Multi Screen)
Donkey Kong Circus (Panorama Screen)
Donkey Kong II (Multi Screen)
Donkey Kong Jr.
Donkey Kong Jr. (Panorama Screen)
Donkey Kong Jr. (Table Top)
Dungeons & Dragons Computer Fantasy Game (Arcade)
Egg (Wide Screen)
Engine Room (Explorer Time & Fun)
Escape (Time & Fun)
Explorers of Space
Fowling
Frog Boaster
Galaxy II
Grab Man (Game & Time)
Hippo Teeth (Mini Time & Fun)
Hippo Teeth (Sporty Time & Fun)
Hot Line (Mini Time & Fun)
Hot Line (Sporty Time & Fun)
Las Vegas (LCD Game Digital)
Lifeboat (Multi Screen)
Mario Bros. (Multi Screen)
Mario's Bombs Away (Panorama Screen)
Mickey Mouse (Panorama Screen)
Mickey Mouse (Wide Screen)
Monkey (Time & Fun)
Monkey Jump (Arcade Time & Fun)
Motor Cross
Pac Man
Pancake (Time & Fun)
Parachute (Wide Screen)
Penguin Land (LSI Game Double Play)
Pirate (Time & Fun)
Roller Coaster (Explorer Time & Fun)
Safari (Time & Fun)
Sleep Walker (Time & Fun)
Snoopy (Panorama Screen)
Snoopy (Table Top)
Snoopy Tennis (Wide Screen)
Sub Chase
Tennis Menace (Sporty Time & Fun)
Tom & Jerry Popper (LCD Card Game)
Towering Rescue (LCD Card Game)
Tron
Turtle Bridge (Wide Screen)
Wild Man Jump (Electronic Tini-Arcade)
```

</details>

## Controls

RetroBat configures controllers automatically for all emulators. The game buttons change from one game to another.

### libretro: gw

Only the buttons used to play are on the controller (D-pad and buttons). The unit's buttons go through a menu:

<table><thead><tr><th width="229">RetroBat controller</th><th>Action</th></tr></thead><tbody><tr><td>START</td><td>Shows or hides the help: the game's buttons on the controller</td></tr><tr><td>SELECT</td><td>Opens the menu, then goes to the next choice (Game A, Game B, Time, Zoom…)</td></tr><tr><td>START (menu open)</td><td>Confirms the choice</td></tr></tbody></table>

The game can also be played with the mouse: a click on a button of the unit presses it.

### MAME (libretro: mame and mame64)

<table><thead><tr><th width="220.25">RetroBat controller</th><th>Game &#x26; Watch</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad or direction buttons</td></tr><tr><td>SOUTH, EAST…</td><td>Action buttons of the game</td></tr><tr><td>START</td><td>Game A</td></tr><tr><td>L3</td><td>ACL (reset)</td></tr></tbody></table>

With **mame64**, **Game B** is on the **2** key of the keyboard and **Time** on the **5** key.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="347.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro: gw: saves (high scores)</td><td><code>saves\gameandwatch</code></td></tr><tr><td>libretro: mame: save states</td><td><code>saves\gameandwatch\libretro.mame</code></td></tr><tr><td>libretro: mame: game saves, configuration</td><td><code>saves\mame\nvram</code>, <code>saves\mame\cfg</code></td></tr><tr><td>MAME: game saves</td><td><code>saves\mame\nvram</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>MAME: controls configuration</td><td><code>saves\mame\cfg</code></td></tr><tr><td>Artwork (background of MAME games)</td><td><code>saves\mame\artwork</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Playing with MAME

1. Copy the MAME romset of the game (for example `gnw_dkong.zip`) to `roms\gameandwatch`.
2. Copy its artwork (a `.zip` with the same name, for example `gnw_dkong.zip`) to `saves\mame\artwork`. Without it the game runs, but only the LCD segments are shown, without the background.
3. Update the game list, then choose **libretro: mame** or **mame64** for this game (game advanced options). For more details, see the [**Configuration of systems and games**](../../../navigation/configuration-of-systems-and-games.md) page.

### Other useful options

| Emulator               | Option                                 | Effect                                           |
| ---------------------- | -------------------------------------- | ------------------------------------------------ |
| libretro: mame, mame64 | **VISUAL RENDERING > DISABLE ARTWORK** | Shows the LCD screen alone, without the artwork. |

## Known issues

| Issue                                             | Solution                                                                                                                     |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| A `.zip` game does not start                      | It is a MAME romset: libretro: gw only reads `.mgw` files. Choose **libretro: mame** or **mame64** for this game.            |
| MAME game without background, only the LCD screen | Add the game's artwork to `saves\mame\artwork`, with the same name as the romset, and check that **DISABLE ARTWORK** is off. |
| No save state with libretro: gw                   | The core does not support them. Use **libretro: mame**.                                                                      |
| mame64: Game B or Time does not respond           | Keys **2** (Game B) and **5** (Time) of the keyboard.                                                                        |
