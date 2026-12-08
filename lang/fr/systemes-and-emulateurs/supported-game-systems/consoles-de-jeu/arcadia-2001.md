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

<table><thead><tr><th width="331.5">Manette RetroBat</th><th>Arcadia 2001</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Disque directionnel</td></tr><tr><td>SUD</td><td>1</td></tr><tr><td>EST</td><td>2</td></tr><tr><td>OUEST</td><td>3</td></tr><tr><td>NORD</td><td>4</td></tr><tr><td>R1</td><td>5</td></tr><tr><td>L1</td><td>6</td></tr><tr><td>R2</td><td>7</td></tr><tr><td>L2</td><td>8</td></tr><tr><td>START</td><td>0</td></tr><tr><td>SELECT</td><td>9</td></tr></tbody></table>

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
