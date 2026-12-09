---
description: Fantasy console
---

# Vircon32

<div align="left"><figure><img src="../../../.gitbook/assets/image (904).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

**Vircon32** est une console imaginaire (« fantasy console ») 32 bits créée par Carra en 2022. Elle a été pensée comme une vraie console : une machine complète et figée (écran 640 × 360, manettes, cartes mémoire), avec ses propres outils de développement en C. Les jeux, créés par la communauté, sont des cartouches `.v32`.

{% embed url="https://docs.libretro.com/library/vircon32/" %}

## En bref

<table><thead><tr><th width="297.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\vircon32</code></td></tr><tr><td><strong>Extensions</strong></td><td>.v32 .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: vircon32</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (intégré au core)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: vircon32</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="164">Émulateur</th><th width="144">Pour qui ?</th><th width="265">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: vircon32</strong> (défaut)</td><td>Tout le monde</td><td>Seul émulateur de la console, jusqu'à 4 joueurs.</td><td>—</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire : le BIOS standard de Vircon32 est intégré au core.

## Quel format de jeu ?

<table><thead><tr><th width="192.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.v32</strong></td><td>Cartouche Vircon32.</td></tr><tr><td><strong>.zip</strong></td><td>Cartouche compressée.</td></tr></tbody></table>

Les jeux se téléchargent sur le site de Vircon32 (rubrique [**Games**](https://www.vircon32.com/games.html)).

## Contrôles

RetroBat configure automatiquement les manettes (jusqu'à 4 joueurs). La manette Vircon32 a une croix, quatre boutons, deux gâchettes et Start.

<table><thead><tr><th width="239">Manette RetroBat</th><th>Vircon32</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>NORD</td><td>X</td></tr><tr><td>OUEST</td><td>Y</td></tr><tr><td>L1 / R1</td><td>L / R</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                               | Dossier                            |
| ------------------------------------- | ---------------------------------- |
| Cartes mémoire (`.memc`, une par jeu) | `saves\vircon32`                   |
| Sauvegardes instantanées              | `saves\vircon32\libretro.vircon32` |
