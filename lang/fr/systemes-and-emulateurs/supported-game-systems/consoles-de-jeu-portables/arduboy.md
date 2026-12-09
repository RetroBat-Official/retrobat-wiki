---
description: Kevin Bates
---

# Arduboy

<div align="left"><figure><img src="../../../.gitbook/assets/arduboy.png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

L'**Arduboy** est une console portable open source de la taille d'une carte de crédit, créée par Kevin Bates et financée sur Kickstarter en 2015. Elle repose sur la plateforme Arduino : un microcontrôleur ATmega32U4, un écran OLED monochrome de 128 × 64 pixels, une croix et deux boutons A et B. Les centaines de jeux, créés par la communauté, sont gratuits.

{% embed url="https://fr.wikipedia.org/wiki/Arduboy" %}

## En bref

<table><thead><tr><th width="287.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\arduboy</code></td></tr><tr><td><strong>Extensions</strong></td><td>.hex .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: arduous</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: ardens</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: arduous</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                      | Pour qui ?                                    | Points forts                                 | Limites                          |
| ------------------------------ | --------------------------------------------- | -------------------------------------------- | -------------------------------- |
| **libretro: arduous** (défaut) | Tout le monde                                 | RetroAchievements.                           | Pas de sauvegardes instantanées. |
| **libretro: ardens**           | Joueurs qui veulent sauvegarder à tout moment | Émulation précise, sauvegardes instantanées. | —                                |

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="196.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.hex</strong></td><td>Jeu Arduboy (programme compilé).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Jeu compressé.</td></tr></tbody></table>

Les jeux se téléchargent gratuitement, par exemple sur le site de la communauté Arduboy.

## Contrôles

RetroBat configure automatiquement les manettes. La console a une croix et deux boutons, A et B.

<table><thead><tr><th width="275.25">Manette RetroBat</th><th>Arduboy</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>SUD</td><td>B</td></tr></tbody></table>

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                | Dossier                         |
| -------------------------------------- | ------------------------------- |
| Sauvegardes des jeux (EEPROM, `.srm`)  | `saves\arduboy`                 |
| Core ardens : sauvegardes instantanées | `saves\arduboy\libretro.ardens` |
