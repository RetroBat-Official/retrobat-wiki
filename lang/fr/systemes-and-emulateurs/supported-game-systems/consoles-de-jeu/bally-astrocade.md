---
description: Bally Manufacturing
---

# Bally Astrocade

<div align="left"><figure><img src="../../../.gitbook/assets/image (891).png" alt="" width="427"><figcaption></figcaption></figure></div>

## Présentation

La **Bally Astrocade** (Bally, 1978), d'abord appelée Bally Professional Arcade, reprend le matériel des bornes d'arcade de Midway. Elle intègre quatre programmes (Gunfight, Checkmate, Scribbling et une calculatrice) et un pavé de 24 touches. Sa manette en forme de crosse réunit un joystick, une gâchette et un bouton rotatif. La cartouche Bally BASIC permet aussi de programmer.

{% embed url="https://fr.wikipedia.org/wiki/Astrocade" %}

## En bref

<table><thead><tr><th width="272.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\astrocade</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>astrocde.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (joystick et gâchette) ; pavé et bouton rotatif au clavier</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="152.75">Émulateur</th><th width="148.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Menu RetroArch, sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="134">Fichier</th><th width="163">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>astrocde.zip</code></td><td><code>bios</code></td><td><code>astro.bin</code></td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>astrocde.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="155.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>astrocde</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure le joystick et la gâchette de la manette. Le pavé de la console et le bouton rotatif sont au clavier.

<table><thead><tr><th width="231.5">Manette de la console</th><th>Commande</th></tr></thead><tbody><tr><td>Joystick</td><td>Croix directionnelle</td></tr><tr><td>Gâchette</td><td>Bouton 1 de MAME (SUD avec libretro: mame)</td></tr><tr><td>Bouton rotatif</td><td>Touches Z / X</td></tr><tr><td>Pavé de 24 touches</td><td>Clavier (chiffres 0 à 9 pour les choix des menus)</td></tr></tbody></table>

Au démarrage, la console affiche un menu : choisissez le jeu ou le nombre de joueurs avec les chiffres du clavier.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="327.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core mame : sauvegardes instantanées</td><td><code>saves\astrocade\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Jouer à plusieurs

L'option **CONTRÔLES > BRANCHER DES MANETTES SUPPLÉMENTAIRES** branche des manettes sur les ports 2, 3 et 4.

## Problèmes connus

<table><thead><tr><th width="269">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>astrocde.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr><tr><td>Le jeu reste sur un menu</td><td>Choisissez une entrée avec les chiffres du clavier.</td></tr></tbody></table>
