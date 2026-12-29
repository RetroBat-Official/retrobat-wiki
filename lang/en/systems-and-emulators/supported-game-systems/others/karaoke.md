# Karaoke

## Overview

The **Karaoke** system plays songs in the **CD+G** format: the music in an `.mp3` file, the lyrics and pictures in a `.cdg` file. It is the format of karaoke CDs from the 1980s to the 2000s, still widely used. The lyrics are shown on screen and change color in time with the song.

RetroBat plays them with **PocketCDG**, a libretro core.

{% embed url="https://docs.libretro.com/library/pocketcdg/" %}

## At a glance

<table><thead><tr><th width="252.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\karaoke</code></td></tr><tr><td><strong>Extensions</strong></td><td>.cdg (with the <code>.mp3</code> of the same name)</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: pocketcdg</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th>Emulator</th><th width="104">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: pocketcdg</strong> (default)</td><td>Everyone</td><td>Only CD+G player in RetroBat.</td><td>No fast forward or rewind inside the song.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which song format?

<table><thead><tr><th width="126.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.cdg</strong></td><td>Lyrics and pictures of the song. This is the file shown in the list.</td></tr><tr><td><strong>.mp3</strong></td><td>Music of the song, with the same name as the <code>.cdg</code>, in the same folder.</td></tr></tbody></table>

For example: `roms\karaoke\My song.cdg` and `roms\karaoke\My song.mp3`. Songs can be stored in subfolders.

Songs sold as `.zip` (one `.mp3` and one `.cdg`) must be unzipped.

## Controls

RetroBat sets up the controller automatically. The core only uses two buttons:

<table><thead><tr><th width="199">RetroBat controller</th><th>Action</th></tr></thead><tbody><tr><td>SELECT</td><td>Pause / resume</td></tr><tr><td>R1</td><td>Stops the song and returns to the list</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="181.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="256.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>Immediate return to the list</td><td>The <code>.mp3</code> is missing, or its name is not exactly the <code>.cdg</code> name (in the same folder): without it, the song does not start.</td></tr><tr><td>The song does not appear in the list</td><td>Only <code>.cdg</code> files are shown: unzip the <code>.zip</code> files and check that the <code>.cdg</code> is there.</td></tr></tbody></table>
