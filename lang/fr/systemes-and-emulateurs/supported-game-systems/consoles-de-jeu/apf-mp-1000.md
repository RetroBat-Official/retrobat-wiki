---
description: APF Electronics Inc.
---

# APF MP-1000

<div align="left"><figure><img src="../../../.gitbook/assets/image (889).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

L'**APF M-1000** (APF Electronics, 1978), aussi appelée MP-1000, est une console à cartouches. Ses deux manettes combinent un joystick, un bouton de tir et un pavé de 12 touches. Le jeu Rocket Patrol est intégré à la console. Avec l'extension Imagination Machine, elle devient un ordinateur avec clavier et lecteur de cassettes.

{% embed url="https://fr.wikipedia.org/wiki/APF-M1000" %}

## En bref

<table><thead><tr><th width="286.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\apfm1000</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>apfm1000.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (joystick) ; pavé au clavier</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="150.25">Émulateur</th><th width="149.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Menu RetroArch, sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="141.5">Fichier</th><th width="158.75">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>apfm1000.zip</code></td><td><code>bios</code></td><td><code>apf_4000.rom</code> (BIOS standard), <code>trash-ii.bin</code> et <code>mod_bios.bin</code> (variantes)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>apfm1000.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="140.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>apfm1000</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure le joystick de la manette. Dans MAME, le bouton de tir et le pavé de la console sont des touches du clavier :

<table><thead><tr><th width="207">Manette de la console</th><th width="241.25">Joueur 1</th><th>Joueur 2</th></tr></thead><tbody><tr><td>Joystick</td><td>Croix directionnelle</td><td>Croix directionnelle (manette 2)</td></tr><tr><td>Tir (Enter)</td><td>Entrée du pavé numérique</td><td>Entrée</td></tr><tr><td>Effacer (Clear)</td><td>Suppr du pavé numérique</td><td>Suppr</td></tr><tr><td>Touches 0 à 9</td><td>0 à 9 du pavé numérique</td><td>0 à 9 du clavier</td></tr></tbody></table>

Pour jouer sans clavier, créez un profil [**PadToKey**](../../../controleurs/pad2key.md) qui place ces touches sur la manette.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="337.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core mame : sauvegardes instantanées</td><td><code>saves\apfm1000\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="296.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>apfm1000.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr><tr><td>Impossible de tirer ou de lancer la partie</td><td>Le tir et le pavé sont au clavier : touche Entrée du pavé numérique, chiffres du pavé numérique.</td></tr></tbody></table>
