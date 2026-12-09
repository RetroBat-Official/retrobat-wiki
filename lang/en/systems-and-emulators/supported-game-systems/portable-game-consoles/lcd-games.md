# LCD Games

<div align="left"><figure><img src="../../../.gitbook/assets/image (880).png" alt="" width="501"><figcaption></figcaption></figure></div>

## Overview

**LCD games** are the handheld electronic games of the 1980s and 1990s: Tiger Electronics, Konami, Bandai, Casio, Tomy, Nelsonic… Each device holds a single game, which shows fixed figures on a liquid crystal display (LCD). Many adapted arcade games or famous licences (films, cartoons, Sonic, Mortal Kombat…).

Nintendo's **Game & Watch** have their own system in RetroBat. The **LCD Games** system holds the other brands.

{% embed url="https://en.wikipedia.org/wiki/Handheld_electronic_game" %}

## At a glance

<table><thead><tr><th width="237.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\lcdgames</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys; not with libretro: gw</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

By default, **LCD Games** is grouped with the **Game & Watch** system: its games appear in the Game & Watch group. To split it, see the [**System view and game view**](../../../navigation/system-view-and-game-view.md#grouped-systems) page, _Grouped systems_ section.

## Which emulator should I use?

The two emulator families do not use the same files: an `.mgw` game only works with **libretro: gw**, a MAME romset only with MAME.

<table><thead><tr><th width="152.75">Emulator</th><th width="162.25">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>Emulates the real chip of each game: hundreds of games. Save states, netplay.</td><td>MAME romsets, plus an artwork file to add for the device background.</td></tr><tr><td><strong>libretro: gw</strong></td><td>Games from the libretro: gw pack</td><td>Ready-to-play simulators, device background included.</td><td>Only a few games, and only as <code>.mgw</code> zipped in a <code>.zip</code> in this system. No save states or netplay.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Same games as libretro: mame, with standalone MAME.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

The libretro: gw pack mostly holds Game & Watch games: it is described on the **Game & Watch** page.

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="109.5">Format</th><th width="166.5">Emulator</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong></td><td>MAME</td><td>MAME romset of the game (for example <code>tgaiden.zip</code> for Tiger's Ninja Gaiden). The LCD screen is included in the romset.</td></tr><tr><td><strong>.zip</strong></td><td>libretro: gw</td><td><code>.mgw</code> simulator zipped in a <code>.zip</code>.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically for every emulator. Buttons change from one game to another.

### MAME (libretro: mame and mame64)

<table><thead><tr><th width="339">RetroBat controller</th><th>LCD game</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad or direction buttons</td></tr><tr><td>SOUTH, EAST, WEST, NORTH, L1, R1…</td><td>Game action buttons</td></tr><tr><td>START, SELECT</td><td>Start, Select, Mode… buttons, depending on the game</td></tr></tbody></table>

The MAME menu **Input (this machine)** lists the game buttons and where they are on the controller. With **mame64**, open it with **SELECT + SOUTH** or the **TAB** key.

### libretro: gw

<table><thead><tr><th width="220.25">RetroBat controller</th><th>Action</th></tr></thead><tbody><tr><td>START</td><td>Shows or hides the help: the game buttons on the controller</td></tr><tr><td>SELECT</td><td>Opens the menu, then moves to the next choice (Game A, Game B, Time, Zoom…)</td></tr><tr><td>START (menu open)</td><td>Confirms the choice</td></tr></tbody></table>

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

| Content                           | Folder                         |
| --------------------------------- | ------------------------------ |
| libretro: gw: saves (high scores) | `saves\lcdgames`               |
| libretro: mame: save states       | `saves\lcdgames\libretro.mame` |
| MAME: game saves                  | `saves\mame\nvram`             |
| MAME: save states                 | `saves\mame\states`            |
| MAME: key configuration           | `saves\mame\cfg`               |
| Artwork (MAME game backgrounds)   | `saves\mame\artwork`           |
| Screenshots                       | `screenshots`                  |

## Guides

### Playing with MAME

1. Copy the game's MAME romset (for example `tgaiden.zip`) to `roms\lcdgames`.

<div align="left"><figure><img src="../../../.gitbook/assets/image (884).png" alt=""><figcaption></figcaption></figure></div>

2. Copy its artwork (a `.zip` with the same name, for example `tgaiden.zip`) to `saves\mame\artwork`. Without it, the game runs, but only the LCD screen shows, without the device background.

<div align="left"><figure><img src="../../../.gitbook/assets/image (885).png" alt=""><figcaption></figcaption></figure></div>

3. Update the game list.

### Other useful options

<table><thead><tr><th width="215.75">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>libretro: mame, mame64</td><td><strong>VISUAL RENDERING > DISABLE ARTWORK</strong></td><td>Shows the LCD screen alone, without the artwork.</td></tr></tbody></table>

## Known issues

| Issue                                             | Solution                                                                                                                   |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| MAME game without background, only the LCD screen | Add the game artwork to `saves\mame\artwork`, with the same name as the romset, and check that **DISABLE ARTWORK** is off. |
| A game does not start with libretro: gw           | This core only reads `.mgw` files: a MAME romset only works with **libretro: mame** or **mame64**.                         |
| The game does not react to START                  | The power button is not the same in every game: check the MAME **Input (this machine)** menu.                              |
| LCD games do not show in the system list          | They are in the **Game & Watch** group.                                                                                    |
