---
description: VTech
---

# V.Smile

<div align="left"><figure><img src="../../../../.gitbook/assets/image (871).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

The **V.Smile** (VTech, 2004) is an educational console for children aged 3 to 8. Its games mix adventure and learning (reading, maths, logic), often with well-known characters. The controller has a large joystick, four coloured buttons and the OK, Help, Exit and ABC buttons. The **V.Smile Motion** (2008) adds a motion-sensing controller.

{% embed url="https://en.wikipedia.org/wiki/V.Smile" %}

## At a glance

<table><thead><tr><th width="264"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\vsmile</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>vsmile.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?  | Strengths                           | Limitations     |
| ---------------------------- | ---------- | ----------------------------------- | --------------- |
| **libretro: mame** (default) | Everyone   | Runs inside RetroArch.              | No save states. |
| **mame64** (MAME)            | MAME users | Standalone MAME, always up to date. | No save states. |

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="171.25">File</th><th width="156.5">Folder</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>vsmile.zip</code></td><td><code>bios</code></td><td><code>vsmile_v100.bin</code>, <code>vsmile_v102.bin</code>, <code>vsmile_v103.bin</code></td><td>Every emulator (required)</td></tr><tr><td><code>vsmilem.zip</code></td><td><code>bios</code></td><td>V.Smile Motion BIOS</td><td>V.SMILE MOTION model only</td></tr><tr><td><code>vsmile_cart.xml</code>, <code>vsmilem_cart.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge lists</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="144">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong></td><td>Compressed cartridge, or romset from the MAME <code>vsmile_cart</code> / <code>vsmilem_cart</code> software lists.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically.

<table><thead><tr><th width="294">RetroBat controller</th><th>V.Smile</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>Joystick</td></tr><tr><td>SOUTH</td><td>Green</td></tr><tr><td>EAST</td><td>Blue</td></tr><tr><td>WEST</td><td>Yellow</td></tr><tr><td>NORTH</td><td>Red</td></tr><tr><td>L1</td><td>OK</td></tr><tr><td>R1</td><td>Exit</td></tr><tr><td>L2</td><td>Help</td></tr><tr><td>R2</td><td>ABC</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Guides

### Other useful options

<table><thead><tr><th width="329">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>EMULATION > MODEL TO EMULATE</strong></td><td>V.SMILE (default) or V.SMILE MOTION (Motion cartridges, needs <code>vsmilem.zip</code>).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="325.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>vsmile.zip</code> is missing from <code>bios</code>, or it does not match the MAME version.</td></tr><tr><td>A Motion cartridge does not start</td><td>Choose the <strong>V.SMILE MOTION</strong> model and put <code>vsmilem.zip</code> in <code>bios</code>.</td></tr><tr><td>The V.SMILE PRO model does not work</td><td>Expected: MAME does not emulate it yet.</td></tr></tbody></table>
