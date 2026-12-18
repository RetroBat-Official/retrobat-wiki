# Solarus

<div align="left"><figure><img src="../../../.gitbook/assets/image (914).png" alt=""><figcaption></figcaption></figure></div>

## Overview

**Solarus** is a free engine for making 2D action-adventure games, in the spirit of the Super Nintendo Zelda games. Created in 2011, it was used for fan games such as **The Legend of Zelda: Mystery of Solarus DX** or **Tunics!**, and for commercial games such as **Ocean's Heart**.

A Solarus game is called a "quest". Many free quests can be downloaded from the Solarus website.

{% embed url="https://solarus-games.org/en" %}

## At a glance

<table><thead><tr><th width="261.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\solarus</code></td></tr><tr><td><strong>Extensions</strong></td><td>.solarus .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>solarus</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>No (the engine handles the controller itself)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="110.25">Emulator</th><th width="133.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>solarus</strong> (default)</td><td>Everyone</td><td>Solarus 1.6: runs most existing quests.</td><td>Does not run quests made for Solarus 2.</td></tr><tr><td><strong>solarus2</strong></td><td>Recent quests</td><td>Solarus 2: new engine features, START for pause.</td><td>Some quests made before Solarus 2 do not work correctly.</td></tr></tbody></table>

**If in doubt, keep solarus**, and switch to **solarus2** for a quest that needs it.

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="136.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.solarus</strong></td><td>The quest in an archive. Usual distribution format.</td></tr><tr><td><strong>.zip</strong></td><td>The quest in a zip archive. The <code>quest.dat</code> file must be at the root of the archive.</td></tr></tbody></table>

Many quests come as a `data.solarus` file: rename it with the game name (for example `Mystery of Solarus DX.solarus`).

## Controls

RetroBat does not set up the controller: Solarus reads it itself. By default, the engine uses the buttons below (Xbox-type controller); many quests have their own menu to change the buttons, often in the pause menu.

| Game command         | solarus (1.6) | solarus2 (2.0) | Keyboard |
| -------------------- | ------------- | -------------- | -------- |
| Move                 | Left stick    | Left stick     | Arrows   |
| Action (talk, lift…) | SOUTH         | EAST           | Space    |
| Attack (sword)       | EAST          | SOUTH          | C        |
| Item 1               | WEST          | WEST           | X        |
| Item 2               | NORTH         | NORTH          | V        |
| Pause                | L1            | START          | D        |

### Hotkeys

<table><thead><tr><th width="232.75">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Quit the game</td><td>HOTKEY + START</td></tr></tbody></table>

## Useful options

In the advanced system or game settings:

* **DECORATIONS**, **SHADER SET**, **TATTOO**: bezels, shaders and tattoo, as for other systems.
* **VIDEO > VIDEO MODE**, **FORCE FULLSCREEN**, **MONITOR INDEX**: resolution, fullscreen, screen used.

## Folders

<table><thead><tr><th width="247.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Quest saves and settings</td><td><code>%USERPROFILE%\.solarus\&#x3C;quest folder></code></td></tr></tbody></table>

The quest folder name is chosen by its author. To open `%USERPROFILE%`, type it in the address bar of Windows File Explorer.

## Known issues

| Problem                                                                          | Solution                                                                        |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| The quest does not start with solarus, or a message mentions the Solarus version | The quest is made for Solarus 2: choose **solarus2** in the game settings.      |
| Strange behavior with solarus2                                                   | The quest was made for Solarus 1.6: go back to **solarus**.                     |
| The controller does not respond, or the buttons do not suit you                  | Change the buttons in the quest menu, if it has one, or play with the keyboard. |
