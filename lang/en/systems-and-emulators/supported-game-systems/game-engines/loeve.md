# Löve

<div align="left"><figure><img src="../../../.gitbook/assets/image (904).png" alt=""><figcaption></figcaption></figure></div>

## Overview

**LÖVE** (or Love2D) is a free engine for making 2D games, released in 2008. Games are written in **Lua**, a simple language, which makes it popular with beginners and game jams. Commercial games use it too, such as **Balatro** or Mari0.

A LÖVE game is a set of Lua files and assets, often gathered in a `.love` archive. In RetroBat, these games run with LÖVE itself.

{% embed url="https://love2d.org/" %}

{% embed url="https://en.wikipedia.org/wiki/L%C3%B6ve_(game_engine)" %}

## At a glance

<table><thead><tr><th width="241.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\love</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .lua .love .lutro .exe</td></tr><tr><td><strong>Default emulator</strong></td><td>love</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>No (the game handles the controller itself)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="110.25">Emulator</th><th width="111.25">For whom?</th><th width="223">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>love</strong> (default)</td><td>Everyone</td><td>The official LÖVE engine.</td><td>A game made for another LÖVE version may not work.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="134">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.love</strong></td><td>The game, in a zip archive renamed to <code>.love</code>. The usual format of LÖVE games.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>The game in an archive. The <code>main.lua</code> file must be at the root of the archive.</td></tr><tr><td><strong>.exe</strong></td><td>"Fused" game: LÖVE and the game in a single program. RetroBat runs it directly. Leave it in its folder, with its <code>.dll</code> files.</td></tr></tbody></table>

Single `.lua` files and Lutro games (`.lutro`) do not start with LÖVE. Lutro games have their own system, **Lutro**.

## Controls

RetroBat does not set up controllers: each LÖVE game reads the controller and keyboard itself, and picks its own keys. Common controllers (Xbox, PlayStation…) are recognized by most games.

**HOTKEY + START** does not close LÖVE. To quit, use the game menu, **ALT + F4** on the keyboard, or open the [**Game Control Center**](../../../navigation/game-control-center.md) (**HOTKEY + EAST**) and choose **Kill emulator**.

## Folders

<table><thead><tr><th width="302.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Saves of <code>.love</code>, <code>.zip</code>, <code>.7z</code> games</td><td><code>%APPDATA%\LOVE\&#x3C;game name></code></td></tr><tr><td>Saves of <code>.exe</code> games</td><td><code>%APPDATA%\&#x3C;game name></code></td></tr></tbody></table>

To open `%APPDATA%`, type it in the address bar of Windows File Explorer.

## Known issues

<table><thead><tr><th width="307.75">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>"No code to run" message</td><td>The <code>main.lua</code> file is not at the root of the archive: compress the content of the game folder, not the folder itself.</td></tr><tr><td>Blue error screen at launch</td><td>The game was made for another LÖVE version. Look for a version of the game shipped as <code>.exe</code>, which holds its own LÖVE.</td></tr><tr><td>The game does not close with HOTKEY + START</td><td>Quit from the game menu, <strong>ALT + F4</strong>, or <strong>HOTKEY + EAST</strong> then <strong>Kill emulator</strong>.</td></tr><tr><td>A <code>.lua</code> or <code>.lutro</code> file does not start</td><td>These formats are not read by LÖVE (see <a href="loeve.md#which-game-format">Which game format?</a>).</td></tr></tbody></table>
