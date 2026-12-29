---
description: Aduros
---

# WASM-4

<div align="left"><figure><img src="../../../.gitbook/assets/wasm4.png" alt=""><figcaption></figcaption></figure></div>

## Présentation

**WASM-4** est une console imaginaire (« fantasy console ») libre, créée par Bruno Garcia (Aduros) en 2021. Ses limites sont très strictes : écran de 160 × 160 pixels, 4 couleurs, manettes à deux boutons (**X** et **Z**), 1 Ko pour sauvegarder. Les jeux sont des programmes **WebAssembly** (`.wasm`), écrits dans de nombreux langages (C, Rust, Zig, Go…), souvent pendant des game jams.

{% embed url="https://wasm4.org/" %}

## En bref

<table><thead><tr><th width="290.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\wasm4</code></td></tr><tr><td><strong>Extensions</strong></td><td>.wasm .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: wasm4</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: wasm4</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: wasm4</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: wasm4</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="154">Émulateur</th><th width="140">Pour qui ?</th><th width="314.75">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: wasm4</strong> (défaut)</td><td>Tout le monde</td><td>Jusqu'à 4 joueurs, RetroAchievements, jeu en réseau, sauvegardes instantanées.</td><td>—</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="196.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.wasm</strong></td><td>Le jeu WASM-4.</td></tr><tr><td><strong>.zip</strong></td><td>Le jeu compressé.</td></tr></tbody></table>

Les jeux se trouvent sur le site de WASM-4 (rubrique [**Play**](https://wasm4.org/play)).

## Contrôles

RetroBat configure automatiquement les manettes (jusqu'à 4 joueurs). La manette WASM-4 a une croix et deux boutons, X et Z.

<table><thead><tr><th width="276.5">Manette RetroBat</th><th>WASM-4</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>EST ou NORD</td><td>X</td></tr><tr><td>SUD ou OUEST</td><td>Z</td></tr></tbody></table>

Les jeux qui utilisent la souris se jouent avec la souris de l'ordinateur.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="281.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes des jeux</td><td><code>saves\wasm4</code></td></tr><tr><td>Sauvegardes instantanées</td><td><code>saves\wasm4\libretro.wasm4</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>
