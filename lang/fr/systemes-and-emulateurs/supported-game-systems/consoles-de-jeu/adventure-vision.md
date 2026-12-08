---
description: Entex
---

# Adventure Vision

<div align="left"><figure><img src="../../../.gitbook/assets/image (888).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

L'**Adventure Vision** (Entex, 1982) est une console de table avec écran intégré. Son affichage est unique : une colonne de 40 LED rouges et un miroir qui tourne très vite recréent une image de 150 x 40 points. Elle a été vendue moins de deux ans et n'a reçu que quatre jeux : Defender, Super Cobra, Space Force et Turtles.

{% embed url="https://fr.wikipedia.org/wiki/Entex_Adventure_Vision" %}

## En bref

<table><thead><tr><th width="274"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\advision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>advision.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="144">Émulateur</th><th width="145.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Menu RetroArch, sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="132.75">Fichier</th><th width="155.5">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>advision.zip</code></td><td><code>bios</code></td><td><code>ins8048-11kdp_n.u5</code>, <code>cop411l-kcn_n.u8</code></td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>advision.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="152.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>advision</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. La console a un joystick et quatre boutons en losange, numérotés de 1 à 4.

<table><thead><tr><th width="280.25">Manette RetroBat</th><th>Adventure Vision</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Joystick</td></tr><tr><td>NORD</td><td>Bouton 1 (haut)</td></tr><tr><td>EST</td><td>Bouton 2 (droite)</td></tr><tr><td>SUD</td><td>Bouton 3 (bas)</td></tr><tr><td>OUEST</td><td>Bouton 4 (gauche)</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="344">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core mame : sauvegardes instantanées</td><td><code>saves\advision\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="257.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>advision.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr></tbody></table>
