---
description: Bitcorp.
---

# Gamate

<div align="left"><figure><img src="../../../.gitbook/assets/image (907).png" alt="" width="473"><figcaption></figcaption></figure></div>

## Présentation

La **Gamate** (Bit Corporation, 1990) est une console portable taïwanaise à écran monochrome, sortie face à la Game Boy. Elle a été vendue en Asie, en Europe et en Amérique du Nord jusqu'en 1994, avec plusieurs dizaines de jeux sur cartouche.

{% embed url="https://en.wikipedia.org/wiki/Gamate" %}

## En bref

<table><thead><tr><th width="290.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\gamate</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gamate.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                   | Pour qui ?           | Points forts                    | Limites                          |
| --------------------------- | -------------------- | ------------------------------- | -------------------------------- |
| **libretro: mame** (défaut) | Tout le monde        | Intégré à RetroArch.            | Pas de sauvegardes instantanées. |
| **mame64** (MAME)           | Utilisateurs de MAME | MAME autonome, toujours à jour. | Pas de sauvegardes instantanées. |

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="135.25">Fichier</th><th width="165.75">Dossier</th><th width="275.5">Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>gamate.zip</code></td><td><code>bios</code></td><td><code>gamate_bios_bit.bin</code> (b411167df6dd563111729296f4c547f6), <code>gamate_bios_umc.bin</code> (ef67993a94503c4b7798b5901c7dda52)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>gamate.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="136.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>gamate</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes.

<table><thead><tr><th width="312.75">Manette RetroBat</th><th>Gamate</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>START</td><td>Start / Pause</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Problèmes connus

<table><thead><tr><th width="237.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>gamate.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr></tbody></table>
