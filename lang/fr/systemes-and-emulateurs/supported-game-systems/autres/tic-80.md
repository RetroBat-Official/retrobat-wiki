---
description: Nesbox
---

# TIC-80

<div align="left"><figure><img src="../../../.gitbook/assets/image (951).png" alt="" width="315"><figcaption></figcaption></figure></div>

## Présentation

**TIC-80** est un ordinateur imaginaire (« fantasy computer ») libre et gratuit, créé par Vadim Grigoruk (Nesbox) en 2017. Écran de 240 × 136 pixels, 16 couleurs, quatre manettes de huit boutons, clavier et souris : tout est limité volontairement, comme sur les machines des années 1980. Les jeux, écrits en Lua ou dans d'autres langages, sont partagés par la communauté sous forme de cartouches `.tic`.

{% embed url="https://fr.wikipedia.org/wiki/TIC-80" %}

{% embed url="https://tic80.com/" %}

## En bref

<table><thead><tr><th width="311.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\tic80</code></td></tr><tr><td><strong>Extensions</strong></td><td>.tic</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: tic80</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: tic80, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="149">Émulateur</th><th width="158">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: tic80</strong> (défaut)</td><td>Tout le monde</td><td>Jusqu'à 4 joueurs, souris, menu RetroArch, sauvegardes instantanées.</td><td>—</td></tr><tr><td><strong>bizhawk: TIC-80</strong></td><td>Utilisateurs de BizHawk</td><td>Jusqu'à 4 joueurs, souris, sauvegardes instantanées.</td><td>Boutons A / B et X / Y inversés par rapport à TIC-80.</td></tr></tbody></table>

**En cas de doute, gardez libretro: tic80.**

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="210.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.tic</strong></td><td>Cartouche TIC-80.</td></tr></tbody></table>

Les jeux se trouvent sur le site de TIC-80 (rubrique [**Play**](https://tic80.com/play/top)).

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs (jusqu'à 4 joueurs). La manette TIC-80 a une croix et quatre boutons : A, B, X et Y.

<table><thead><tr><th width="224.5">Manette RetroBat</th><th width="255.25">libretro: tic80</th><th>bizhawk: TIC-80</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td><td>Croix</td></tr><tr><td>SUD</td><td>A</td><td>B</td></tr><tr><td>EST</td><td>B</td><td>A</td></tr><tr><td>OUEST</td><td>X</td><td>Y</td></tr><tr><td>NORD</td><td>Y</td><td>X</td></tr></tbody></table>

Les jeux qui utilisent la souris se jouent avec la souris de l'ordinateur. Avec **libretro: tic80**, R2 et L2 font aussi les clics gauche et droit.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. BizHawk utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="327.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core tic80 : sauvegardes des jeux</td><td><code>saves\tic80</code></td></tr><tr><td>Core tic80 : sauvegardes instantanées</td><td><code>saves\tic80\libretro.tic80</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\tic80\bizhawk</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\tic80\bizhawk\sstates\TIC-80</code></td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots</code></p><p>(BizHawk : <code>screenshots\bizhawk\tic80</code>)</p></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="327.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Les boutons ne sont pas les mêmes avec BizHawk</td><td>BizHawk inverse A / B et X / Y : utilisez <strong>libretro: tic80</strong>.</td></tr><tr><td>Le jeu demande d'appuyer sur une touche du clavier</td><td>Certains jeux TIC-80 se jouent au clavier : utilisez le clavier de l'ordinateur.</td></tr></tbody></table>
