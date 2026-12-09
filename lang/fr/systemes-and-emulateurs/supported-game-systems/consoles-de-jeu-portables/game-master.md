---
description: Hartung
---

# Game Master

<div align="left"><figure><img src="../../../.gitbook/assets/image (910).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

Le **Game Master** (Hartung, 1990) est une console portable fabriquée à Hong Kong et vendue surtout en Europe, sous plusieurs noms : Systema 2000 au Royaume-Uni, Videojet Game Master en France, Prodis PDJ-10 en Espagne, Game Tronic, Super Game… Bon marché, elle se voulait une alternative à la Game Boy. Son écran LCD monochrome affiche 61 × 64 pixels. Elle a une croix, deux boutons (A et B), Select et Start, et une vingtaine de jeux sur cartouche.

{% embed url="https://en.wikipedia.org/wiki/Game_Master_(console)" %}

## En bref

<table><thead><tr><th width="274"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\gmaster</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gmaster.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="145.25">Émulateur</th><th width="141.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="124">Fichier</th><th width="147.25">Dossier</th><th width="336.75">Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>gmaster.zip</code></td><td><code>bios</code></td><td><code>d78c11agf_e19.u1</code> (6bff08b5e5f96de405cd56d5f04a08f8)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>gmaster.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME (fournie avec RetroBat)</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="145.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>gmaster</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes.

<table><thead><tr><th width="319">Manette RetroBat</th><th>Game Master</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix</td></tr><tr><td>SUD</td><td>A</td></tr><tr><td>EST</td><td>B</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="350.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>libretro: mame : sauvegardes instantanées</td><td><code>saves\gmaster\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="270.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>gmaster.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr><tr><td>L'écran scintille par moments</td><td>Défaut de la vraie console, reproduit par MAME (très visible dans Finite Zone).</td></tr></tbody></table>
