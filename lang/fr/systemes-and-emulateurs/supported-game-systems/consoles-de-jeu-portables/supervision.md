---
description: Watara
---

# Supervision

<div align="left"><figure><img src="../../../.gitbook/assets/image (915).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

La **Supervision** (Watara, 1992) est une console portable fabriquée à Hong Kong, vendue moins cher que la Game Boy. Son écran LCD monochrome de 160 × 160 pixels affiche 4 niveaux de gris. Un accessoire, le **TV-Link**, permettait de jouer sur un téléviseur, en couleurs. Une soixantaine de jeux sont sortis.

{% embed url="https://fr.wikipedia.org/wiki/Watara_Supervision" %}

## En bref

<table><thead><tr><th width="294"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\supervision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.sv .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: potator</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Oui</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Oui</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Oui</td></tr></tbody></table>

## Quel émulateur choisir ?

Un seul émulateur : le core **libretro: potator** (Potator). Il lit tous les jeux et gère les sauvegardes instantanées, le jeu en réseau et les RetroAchievements.

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

Les jeux sont des fichiers `.sv`, qui peuvent être compressés en `.zip` ou `.7z`.

## Contrôles

RetroBat configure automatiquement la manette.

<table><thead><tr><th width="295.25">Manette RetroBat</th><th>Supervision</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Raccourcis

Le core utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../navigation/hotkeys.md)).

## Dossiers

<table><thead><tr><th width="275.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\supervision</code></td></tr><tr><td>Sauvegardes instantanées</td><td><code>saves\supervision\libretro.potator</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Affichage

L'écran de la Supervision est rémanent, et beaucoup de jeux scintillent sans cet effet. Deux options aident :

<table><thead><tr><th width="287.75">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>RENDU VISUEL > EFFET DE RÉMANENCE LCD</strong></td><td>Mélange les dernières images (1 à 8) pour reproduire la rémanence et réduire le scintillement.</td></tr><tr><td><strong>RENDU VISUEL > PALETTE DE COULEURS</strong></td><td>Couleurs de l'écran : niveaux de gris (par défaut), palettes Potator, couleurs de Game Boy…</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="192.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Les sprites scintillent</td><td>Activez <strong>EFFET DE RÉMANENCE LCD</strong> (2 ou 3 images suffisent en général).</td></tr></tbody></table>
