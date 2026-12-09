---
description: Tiger Electronics
---

# Game.com

<div align="left"><figure><img src="../../../.gitbook/assets/image (908).png" alt="" width="450"><figcaption></figcaption></figure></div>

## Présentation

La **Game.com** (Tiger Electronics, 1997) est une console portable à écran tactile monochrome, avec un stylet. Elle a été la première console portable à proposer un accès à Internet (avec un modem) et un agenda. Une vingtaine de jeux sont sortis, dont des adaptations de Resident Evil 2, Sonic Jam ou Duke Nukem 3D.

{% embed url="https://fr.wikipedia.org/wiki/Game.com" %}

## En bref

<table><thead><tr><th width="275.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\gamecom</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z .tgc</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gamecom.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="156.5">Émulateur</th><th width="156.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Intégré à RetroArch.</td><td>Pas de sauvegardes instantanées.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Pas de sauvegardes instantanées.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="126.5">Fichier</th><th width="153.75">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>gamecom.zip</code></td><td><code>bios</code></td><td><code>internal.bin</code> (f7bcefb6daf923c8e5ea2eb69f619efe), <code>external.bin</code> (813364d4863b1d7b7b8fd6a97a416bcf)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>gamecom.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="141.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong>, <strong>.tgc</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>gamecom</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes. La console a une croix, quatre boutons A, B, C et D, les boutons Menu et Pause, et un écran tactile.

<table><thead><tr><th width="316.5">Manette RetroBat</th><th>Game.com</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix</td></tr><tr><td>OUEST</td><td>A</td></tr><tr><td>NORD</td><td>B</td></tr><tr><td>SUD</td><td>C</td></tr><tr><td>EST</td><td>D</td></tr><tr><td>L1</td><td>Menu</td></tr><tr><td>R1</td><td>Pause</td></tr><tr><td>R2</td><td>Appui du stylet</td></tr></tbody></table>

Au clavier (MAME) : `S` pour le son, `N` pour la remise à zéro.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Problèmes connus

<table><thead><tr><th width="224">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>gamecom.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr></tbody></table>
