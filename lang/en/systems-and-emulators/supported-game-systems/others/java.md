---
description: J2ME
---

# Java ME

<div align="left"><figure><img src="../../../.gitbook/assets/image (915).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

**Java ME** (or **J2ME**, Java 2 Micro Edition), launched by Sun in 2001, was the gaming platform of mobile phones before smartphones. Nokia, Sony Ericsson, Motorola, Samsung, Siemens…: thousands of games, often based on famous licenses, were played with the phone keypad.

RetroBat runs these games with **FreeJ2ME-Plus**, a Java ME emulator as a libretro core. It runs the game in Java, in the background: **Java must be installed** on the computer.

{% embed url="https://en.wikipedia.org/wiki/Java_Platform,_Micro_Edition" %}

## At a glance

<table><thead><tr><th width="239"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\j2me</code></td></tr><tr><td><strong>Extensions</strong></td><td>.jar</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: freej2me</td></tr><tr><td><strong>BIOS</strong></td><td><code>freej2me-lr.jar</code> (included with RetroBat); Java to install</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="118">Emulator</th><th width="102.75">For whom?</th><th width="306.75">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: freej2me</strong> (default)</td><td>Everyone</td><td>Only Java ME emulator in RetroBat. Adjustable phone screen resolution.</td><td>Needs Java. No save state.</td></tr></tbody></table>

## Requirement: install Java

FreeJ2ME-Plus needs Java (version 8 or later), which is not included with RetroBat.

1. Download **Temurin JRE** (Windows, x64, `.msi` file) from the Adoptium website.
2. Run the installer and keep the **Add to PATH** option enabled.
3. Restart RetroBat.

{% embed url="https://adoptium.net/temurin/releases/?package=jre&os=windows&arch=x64" %}

Without Java, the game does not start and RetroBat returns to the game list.

## BIOS

<table><thead><tr><th width="165.25">File</th><th width="73.25">Folder</th><th width="310.25">md5</th><th>Purpose</th></tr></thead><tbody><tr><td><code>freej2me-lr.jar</code></td><td><code>bios</code></td><td>a6f31483d1da4558cc19025e21f95c1d</td><td>Java program of FreeJ2ME-Plus. Included with RetroBat, checked by the BIOS check.</td></tr></tbody></table>

Do not replace this file with another version: it must match the included core.

## Which game format?

| Format   | Description       |
| -------- | ----------------- |
| **.jar** | The Java ME game. |

Some games come with a `.jad` file: only the `.jar` is needed.

## Controls

RetroBat sets up the controller automatically. The buttons reproduce the keys of a phone.

<table><thead><tr><th width="239">RetroBat controller</th><th>Phone</th></tr></thead><tbody><tr><td>D-pad</td><td>Directions</td></tr><tr><td>Left stick</td><td>2 / 4 / 6 / 8</td></tr><tr><td>WEST</td><td>OK (center key, "Fire")</td></tr><tr><td>SOUTH</td><td>7</td></tr><tr><td>EAST</td><td>9</td></tr><tr><td>NORTH</td><td>0</td></tr><tr><td>L1 / R1</td><td>1 / 3</td></tr><tr><td>L2 / R2</td><td>* / #</td></tr><tr><td>L3</td><td>5</td></tr><tr><td>R3</td><td>Clear (CLR)</td></tr><tr><td>SELECT</td><td>Left soft key</td></tr><tr><td>START</td><td>Right soft key</td></tr><tr><td>Right stick, mouse</td><td>Pointer (touchscreen phones)</td></tr></tbody></table>

The left and right soft keys confirm the choices shown at the bottom of the game screen (Menu, OK, Back…).

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Useful options

In the advanced system or game settings:

* **INTERNAL GAME RESOLUTION**: size of the phone screen (240x320 by default). Each game is made for one size: set it for the game if the picture is cut or surrounded by black.
* **VIDEO > ROTATE SCREEN**: for games made for a phone held sideways.
* **CONTROLS > USE ANALOG AS ENTIRE KEYPAD**: the left stick also gives 1, 3, 7 and 9 on the diagonals; SOUTH, EAST, L1 and R1 are then unused.

## Folders

<table><thead><tr><th width="235.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Game saves</td><td><code>saves\j2me\freej2me\rms</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="326.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>Immediate return to the game list</td><td>Java is not installed, or not in the PATH: install it (see <a href="java.md#requirement-install-java"><strong>Requirement</strong></a>) with <strong>Add to PATH</strong>, then restart RetroBat.</td></tr><tr><td>Picture cut or surrounded by black</td><td>Set <strong>INTERNAL GAME RESOLUTION</strong> for this game (176x208, 240x320, 128x160…).</td></tr><tr><td>The game asks for a key that does nothing</td><td>Games often use the soft keys: try SELECT and START, then the OK key (WEST).</td></tr></tbody></table>
