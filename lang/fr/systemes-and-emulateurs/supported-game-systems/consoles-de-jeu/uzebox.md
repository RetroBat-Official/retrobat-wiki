# Uzebox

<div align="left"><figure><img src="../../../.gitbook/assets/uzebox.png" alt=""><figcaption></figcaption></figure></div>

## Présentation

L'**Uzebox** (2008) est une console rétro open source conçue par Alec Bourque autour d'un microcontrôleur Atmel AVR. Tout se fait en logiciel, y compris l'image et le son. Elle se joue avec des manettes de Super Nintendo ; certains jeux utilisent la souris SNES. Les jeux, créés par la communauté, sont des fichiers `.uze`.

{% embed url="https://fr.wikipedia.org/wiki/Uzebox" %}

## En bref

<table><thead><tr><th width="282.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\uzebox</code></td></tr><tr><td><strong>Extensions</strong></td><td>.uze</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: uzem</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: uzem, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: uzem, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="158.75">Émulateur</th><th width="140.25">Pour qui ?</th><th width="287.75">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: uzem</strong> (défaut)</td><td>Tout le monde</td><td>RetroAchievements, sauvegardes instantanées.</td><td>Un seul joueur.</td></tr><tr><td><strong>bizhawk: Uzem</strong></td><td>Utilisateurs de BizHawk</td><td>Deux joueurs, sauvegardes instantanées dans le menu de RetroBat.</td><td>—</td></tr></tbody></table>

**En cas de doute, gardez libretro: uzem.**

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="151.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.uze</strong></td><td>Jeu Uzebox.</td></tr></tbody></table>

Les jeux se téléchargent sur le site de l'Uzebox (rubrique [**Games**](https://uzebox.org/wiki/index.php?title=Games_and_Demos)).

## Contrôles

RetroBat configure automatiquement les manettes. La manette est celle de la Super Nintendo, avec les mêmes positions de boutons.

<table><thead><tr><th width="250.25">Manette RetroBat</th><th>Uzebox (manette SNES)</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>NORD</td><td>X</td></tr><tr><td>OUEST</td><td>Y</td></tr><tr><td>L1 / R1</td><td>L / R</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. BizHawk utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                              | Dossier                             |
| ------------------------------------ | ----------------------------------- |
| Core uzem : sauvegardes instantanées | `saves\uzebox\libretro.uzem`        |
| BizHawk : sauvegardes instantanées   | `saves\uzebox\bizhawk\sstates\Uzem` |
| BizHawk : captures d'écran           | `screenshots\bizhawk\uzebox`        |

## Problèmes connus

<table><thead><tr><th width="266.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le joueur 2 ne répond pas</td><td>Le core libretro ne gère qu'un joueur : utilisez <strong>bizhawk: Uzem</strong>.</td></tr></tbody></table>
