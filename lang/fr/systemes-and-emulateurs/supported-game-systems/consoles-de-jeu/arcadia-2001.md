---
description: Emerson Radio
---

# Arcadia 2001 (Home Arcade)

<div align="left"><figure><img src="../../../.gitbook/assets/image (890).png" alt="" width="300"><figcaption></figcaption></figure></div>

## Présentation

L'**Arcadia 2001** (Emerson, 1982) est une console à cartouches construite autour du processeur Signetics 2650. Elle a connu plus d'une trentaine de variantes sous d'autres marques (Bandai Arcadia au Japon, Hanimex, Leonardo…), compatibles entre elles. Ses manettes associent un disque directionnel, deux boutons latéraux et un pavé de 12 touches, dans lequel on glisse un cache propre à chaque jeu.

{% embed url="https://fr.wikipedia.org/wiki/Home_Arcade" %}

## En bref

<table><thead><tr><th width="291.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\arcadia</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: amiarcadia</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: amiarcadia</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: amiarcadia</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="181.25">Émulateur</th><th width="141.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: amiarcadia</strong> (défaut)</td><td>Tout le monde</td><td>Sauvegardes instantanées, RetroAchievements, scintillement réduit.</td><td>—</td></tr><tr><td><strong>libretro: mame</strong></td><td>Utilisateurs de MAME</td><td>Toutes les variantes de la console.</td><td>Pas de sauvegardes instantanées.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome.</td><td>Pas de sauvegardes instantanées.</td></tr></tbody></table>

**En cas de doute, gardez libretro: amiarcadia.**

## BIOS

Aucun BIOS n'est nécessaire. Avec MAME, la liste des cartouches `arcadia.xml` peut être placée dans `bios\mame\hash`.

## Quel format de jeu ?

<table><thead><tr><th width="259">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes. Avec libretro: amiarcadia :

| Manette RetroBat                   | Arcadia 2001                         |
| ---------------------------------- | ------------------------------------ |
| Croix directionnelle, stick gauche | Disque directionnel                  |
| Stick droit                        | Touches 1 à 9 du pavé (8 directions) |
| SUD                                | Touche 1                             |
| EST                                | Touche 2 (tir)                       |
| OUEST                              | Touche 4                             |
| NORD                               | Touche 5                             |
| R1                                 | Touche 0                             |
| R2                                 | Touche Entrée                        |
| L3                                 | Touche Effacer                       |
| R3                                 | Touche 6                             |
| START                              | START (console)                      |
| SELECT                             | Bouton A de la console               |
| L1                                 | Bouton B de la console               |
| L2                                 | RESET (console)                      |

Les boutons de la console sont sur la manette du joueur 1. Au clavier : `0` à `9`, `[` pour Effacer, `]` pour Entrée.

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                    | Dossier                             |
| ------------------------------------------ | ----------------------------------- |
| Core amiarcadia : sauvegardes instantanées | `saves\arcadia\libretro.amiarcadia` |

## Guides

### Autres options utiles

<table><thead><tr><th width="356.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>ÉMULATION > RÉGION</strong></td><td>PAL (par défaut) ou NTSC. Passez en NTSC pour les jeux américains et japonais s'ils tournent trop lentement.</td></tr><tr><td><strong>VIDÉO > DÉMULTIPLEXAGE DES SPRITES</strong></td><td>Réduit le scintillement des sprites (activé par défaut).</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="351.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Les sprites scintillent</td><td>Vérifiez que <strong>DÉMULTIPLEXAGE DES SPRITES</strong> est activé (libretro: amiarcadia).</td></tr><tr><td>Le jeu tourne trop lentement ou trop vite</td><td>Changez <strong>RÉGION</strong> (PAL ou NTSC).</td></tr></tbody></table>
