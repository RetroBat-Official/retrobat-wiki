---
description: Epoch Co.
---

# Game Pocket Computer

<div align="left"><figure><img src="../../../.gitbook/assets/image (909).png" alt="" width="268"><figcaption></figcaption></figure></div>

## Présentation

Le **Game Pocket Computer** (Epoch, 1984) est l'une des premières consoles portables à cartouches avec un écran LCD matriciel (75 × 64 pixels). Sorti uniquement au Japon, il n'a reçu qu'une poignée de jeux. Il a une croix, quatre boutons (deux à gauche, deux à droite), Start et Select.

{% embed url="https://fr.wikipedia.org/wiki/Epoch_(entreprise)" %}

## En bref

<table><thead><tr><th width="285.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\gamepock</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gamepock.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="147.75">Émulateur</th><th width="151.75">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="134">Fichier</th><th width="150.5">Dossier</th><th width="343">Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>gamepock.zip</code></td><td><code>bios</code></td><td><code>egpcboot.bin</code> (a0dd595eafb407a6a4b4ed800005a394)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>gamepock.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="151.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>gamepock</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes.

<table><thead><tr><th width="307.75">Manette RetroBat</th><th>Game Pocket Computer</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix</td></tr><tr><td>SUD</td><td>Bouton en haut à gauche</td></tr><tr><td>EST</td><td>Bouton en haut à droite</td></tr><tr><td>OUEST</td><td>Bouton en bas à gauche</td></tr><tr><td>NORD</td><td>Bouton en bas à droite</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                              | Dossier                        |
| ------------------------------------ | ------------------------------ |
| Core mame : sauvegardes instantanées | `saves\gamepock\libretro.mame` |
| MAME : sauvegardes instantanées      | `saves\mame\states`            |

## Problèmes connus

<table><thead><tr><th width="236.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>gamepock.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr></tbody></table>
