---
description: Funtech
---

# Super A'Can

<div align="left"><figure><img src="../../../.gitbook/assets/image (846).png" alt="" width="343"><figcaption></figcaption></figure></div>

## Présentation

La **Super A'Can** est une console 16 bits de la société taïwanaise Funtech Entertainment, sortie à Taïwan en 1995. Elle repose sur un processeur Motorola 68000, comme la Mega Drive, avec une puce sonore pilotée par un 6502. Trop chère face à la Super Nintendo et à la Mega Drive, elle a été un échec : la production s'est arrêtée au bout d'un an.

Douze jeux sont sortis, presque tous développés à Taïwan : Sango Fighter, Super Dragon Force, Speedy Dragon, Formosa Duel, Gambling Lord, Super Taiwanese Baseball League, The Son of Evil…

{% embed url="https://fr.wikipedia.org/wiki/Super_A'Can" %}

## En bref

<table><thead><tr><th width="295.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\supracan</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .can .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: v_bear</td></tr><tr><td><strong>BIOS</strong></td><td><code>supracan.zip</code> et <code>umc6650.zip</code> obligatoires</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>core mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="150.25">Émulateur</th><th width="148.25">Pour qui ?</th><th width="197.75">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: v_bear</strong> (défaut)</td><td>Tout le monde</td><td>Émulateur dédié à la Super A'Can : les 12 jeux démarrent, rembobinage.</td><td>Défauts d'image dans Gambling Lord, Journey to the Laugh et Sango Fighter ; Super Dragon Force peut se bloquer pendant les combats. Pas de jeu en réseau.</td></tr><tr><td><strong>libretro: mame</strong></td><td>Utilisateurs de MAME</td><td>Émulation de MAME, jeu en réseau.</td><td>Émulation incomplète (son et image imparfaits) ; 4 jeux ne fonctionnent pas (Formosa Duel, Speedy Dragon, Super Taiwanese Baseball League, Rebel Star). Ne lit pas les <code>.can</code>.</td></tr><tr><td><strong>mame64</strong></td><td>Utilisateurs de MAME</td><td>MAME autonome.</td><td>Mêmes limites que le core mame.</td></tr></tbody></table>

**En cas de doute, gardez libretro: v\_bear.**

## BIOS

Les trois émulateurs ont besoin des programmes internes de la console, au format de MAME :

<table><thead><tr><th width="154.5">Fichier</th><th width="392.25">Contenu (CRC32)</th><th>Dossier</th></tr></thead><tbody><tr><td><code>supracan.zip</code></td><td><code>internal_68k.bin</code> (8d575662), <code>internal_6502_1.bin</code> (fc9fb05f), <code>internal_6502_2.bin</code> (bf950ab7)</td><td><code>bios</code></td></tr><tr><td><code>umc6650.zip</code></td><td><code>umc6650.bin</code> (0ba78597)</td><td><code>bios</code></td></tr><tr><td><code>supracan.xml</code></td><td>Liste des jeux de MAME (softlist)</td><td><code>bios\mame\hash</code></td></tr></tbody></table>

Ces fichiers sont contrôlés par RetroBat. V-Bear reconnaît les BIOS d'après leur contenu, quel que soit leur nom : il les lit aussi décompressés, dans `bios\supracan`, `bios\superacan` ou `bios`. `supracan.xml` ne sert qu'à MAME (option **FORCER LA SOFTWARELIST**).

## Quel format de jeu ?

<table><thead><tr><th width="155.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image d'une cartouche (vidage de la liste MAME).</td></tr><tr><td><strong>.can</strong></td><td>Image d'une cartouche, V-Bear seulement.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé. Super Dragon Force tient en deux fichiers : gardez-les ensemble dans le <code>.zip</code>.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes. La manette Super A'Can a la même disposition qu'une manette Xbox :

<table><thead><tr><th width="250.25">Manette RetroBat</th><th>Super A'Can</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix directionnelle</td></tr><tr><td>SUD</td><td>A</td></tr><tr><td>EST</td><td>B</td></tr><tr><td>OUEST</td><td>X</td></tr><tr><td>NORD</td><td>Y</td></tr><tr><td>L1</td><td>L</td></tr><tr><td>R1</td><td>R</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>START</td></tr></tbody></table>

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../navigation/hotkeys.md)). MAME utilise ceux décrits sur la page [**MAME**](../arcade/mame.md).

## Dossiers

<table><thead><tr><th width="344">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Cores libretro : sauvegardes des jeux</td><td><code>saves\supracan</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><p><code>saves\supracan\libretro.&#x3C;core></code></p><p>(ex. <code>saves\supracan\libretro.v_bear</code>)</p></td></tr><tr><td>MAME : sauvegardes des jeux</td><td><code>saves\mame\nvram</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr></tbody></table>

## Guides

### Options

<table><thead><tr><th width="195.75">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>core v_bear</td><td><strong>ÉMULATION > REMBOBINAGE</strong></td><td>Revenir en arrière dans le jeu.</td></tr><tr><td>core mame, mame64</td><td><strong>ÉMULATION > FORCER LA SOFTWARELIST</strong></td><td><strong>Cartouches Super A'Can</strong> : MAME reconnaît le jeu dans sa liste (<code>bios\mame\hash\supracan.xml</code>).</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="349">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td>Vérifiez que <code>supracan.zip</code> et <code>umc6650.zip</code> sont dans <code>bios</code>.</td></tr><tr><td>Un <code>.can</code> ne démarre pas avec MAME</td><td>Seul V-Bear lit les <code>.can</code>.</td></tr><tr><td>Formosa Duel, Speedy Dragon, Super Taiwanese Baseball League ou Rebel Star ne fonctionne pas avec MAME</td><td>Utilisez V-Bear.</td></tr><tr><td>Super Dragon Force se bloque</td><td>Défaut connu de V-Bear : sauvegardez souvent (sauvegarde instantanée).</td></tr></tbody></table>
