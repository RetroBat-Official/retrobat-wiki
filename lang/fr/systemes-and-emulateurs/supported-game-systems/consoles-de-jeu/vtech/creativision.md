---
description: VTech
---

# CreatiVision

<div align="left"><figure><img src="../../../../.gitbook/assets/image (902).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

La **CreatiVision** (VTech, 1982) est une console hybride, à mi-chemin entre console de jeu et ordinateur. Ses deux manettes, rangées sur le dessus, associent un joystick, deux boutons de tir et un clavier en gomme : réunies, elles forment le clavier de l'ordinateur. Chaque jeu était fourni avec une carte à glisser sur la manette pour indiquer les touches. Elle a été vendue sous plusieurs noms (FunVision, Dick Smith Wizzard, Hanimex Rameses…).

{% embed url="https://fr.wikipedia.org/wiki/VTech_CreatiVision" %}

## En bref

<table><thead><tr><th width="285.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\crvision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .rom .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: jollycv</td></tr><tr><td><strong>BIOS</strong></td><td><code>bioscv.rom</code> (jollycv), <code>crvision.zip</code> (MAME)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: jollycv, libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: jollycv</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: jollycv, libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="152.75">Émulateur</th><th width="144.75">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: jollycv</strong> (défaut)</td><td>Tout le monde</td><td>RetroAchievements, sauvegardes instantanées, jeu en réseau, démarrage direct des jeux.</td><td>—</td></tr><tr><td><strong>libretro: mame</strong></td><td>Utilisateurs de MAME</td><td>Sauvegardes instantanées, jeu en réseau, cassettes.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: jollycv.**

## BIOS

<table><thead><tr><th width="134.75">Fichier</th><th width="151.25">Dossier</th><th width="175.75">md5</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>bioscv.rom</code></td><td><code>bios</code></td><td>3b1ef759d8e3fb4071582efd33dd05f9</td><td>BIOS de la console</td><td>libretro: jollycv (obligatoire)</td></tr><tr><td><code>crvision.zip</code></td><td><code>bios</code></td><td></td><td><code>crvision.u20</code> (même fichier que <code>bioscv.rom</code>)</td><td>libretro: mame, mame64 (obligatoire)</td></tr><tr><td><code>crvision.xml</code></td><td><code>bios\mame\hash</code></td><td></td><td>Liste des cartouches de MAME</td><td>libretro: mame, mame64</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="166.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>crvision</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes (deux joueurs).

| Manette RetroBat          | libretro: jollycv | MAME (libretro: mame, mame64) |
| ------------------------- | ----------------- | ----------------------------- |
| Croix directionnelle      | Joystick          | Joystick                      |
| SUD                       | Tir gauche        | Bouton 2                      |
| EST                       | Tir droit         | —                             |
| OUEST                     | —                 | Bouton 1                      |
| SELECT                    | Start 1           | —                             |
| START                     | Start 2           | —                             |
| L2 + SELECT ou L2 + START | RESET             | —                             |

Avec MAME, les autres touches de la console sont au clavier.

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="345.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core jollycv : sauvegardes instantanées</td><td><code>saves\crvision\libretro.jollycv</code></td></tr><tr><td>Core mame : sauvegardes instantanées</td><td><code>saves\crvision\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Démarrage des jeux

Sur la vraie console, il faut appuyer sur RESET pour prendre la main au lancement d'un jeu. Avec libretro: jollycv, RetroBat fait ce RESET automatiquement : le jeu se joue tout de suite.

### Autres options utiles

<table><thead><tr><th width="152">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>libretro: jollycv</td><td><strong>RENDU VISUEL > DÉSACTIVER LA LIMITE DE SPRITES</strong></td><td>Supprime les clignotements quand beaucoup d'objets sont à l'écran.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="312.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas avec jollycv</td><td><code>bioscv.rom</code> manque dans <code>bios</code>, ou son md5 ne correspond pas.</td></tr><tr><td>Le jeu ne démarre pas avec MAME</td><td><code>crvision.zip</code> manque dans <code>bios</code>.</td></tr></tbody></table>
