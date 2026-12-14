---
description: Discrete Integrated Circuit Emulator
---

# Dice

<div align="left"><figure><img src="../../../.gitbook/assets/image (934).png" alt="" width="128"><figcaption></figcaption></figure></div>

## Présentation

**DICE** (Discrete Integrated Circuit Emulator) émule les tout premiers jeux d'arcade, sortis entre 1972 et 1977. Ces bornes n'ont pas de processeur : le jeu est câblé avec des dizaines de puces logiques, et DICE simule chacune d'elles. On y trouve **Pong** (Atari, 1972), Space Race, Gotcha, Breakout ou Quadrapong, qui se joue à quatre.

Dans RetroBat, DICE est un core libretro, portage du DICE d'origine.

{% embed url="https://docs.libretro.com/library/dice/#compatibility" %}

## En bref

<table><thead><tr><th width="312.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\dice</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .dmy</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: dice</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="137.75">Émulateur</th><th width="137.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: dice</strong> (défaut)</td><td>Tout le monde</td><td>Seul émulateur de ces jeux, y compris ceux que MAME ne gère pas.</td><td>Pas de sauvegarde instantanée. Demande un processeur assez rapide.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="122.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dmy</strong></td><td>Fichier de lancement d'un jeu sans ROM (Pong, Breakout…). Ces jeux sont entièrement simulés par DICE : il suffit d'un petit fichier qui porte le nom du jeu.</td></tr><tr><td><strong>.zip</strong></td><td>Romset d'un jeu qui a une ROM sur sa carte (Jet Fighter, Stunt Cycle…).</td></tr></tbody></table>

Les fichiers `.dmy` se téléchargent dans le dossier **dummy\_files** du dépôt de dice-libretro (lien ci-dessus). Un `.dmy` peut aussi être rangé dans un `.zip` du même nom (`pong.zip` contenant `pong.dmy`), comme le proposent certains gestionnaires de romsets.

Le nom du fichier doit être exactement celui de la liste :

| Jeu            | Fichier        | Éditeur | Année | ROM ? |
| -------------- | -------------- | ------- | ----- | ----- |
| Anti-Aircraft  | `antiaircraft` | Atari   | 1975  | Oui   |
| Attack         | `attack`       | Exidy   | 1977  | Oui   |
| Breakout       | `breakout`     | Atari   | 1976  | Non   |
| Clean Sweep    | `cleansweep`   | Ramtek  | 1974  | Oui   |
| Crash 'N Score | `crashnscore`  | Atari   | 1975  | Oui   |
| Crossfire      | `crossfire`    | Atari   | 1975  | Non   |
| Gotcha         | `gotcha`       | Atari   | 1973  | Non   |
| Hi-Way         | `hiway`        | Atari   | 1975  | Non   |
| Indy 4         | `indy4`        | Atari   | 1976  | Oui   |
| Jet Fighter    | `jetfighter`   | Atari   | 1975  | Oui   |
| Pin Pong       | `pinpong`      | Atari   | 1974  | Non   |
| Pong           | `pong`         | Atari   | 1972  | Non   |
| Pong Doubles   | `pongdoubles`  | Atari   | 1973  | Non   |
| Quadrapong     | `quadrapong`   | Atari   | 1974  | Non   |
| Rebound        | `rebound`      | Atari   | 1974  | Non   |
| Shark Jaws     | `sharkjaws`    | Atari   | 1975  | Oui   |
| Space Race     | `spacerace`    | Atari   | 1973  | Non   |
| Steeplechase   | `steeplechase` | Atari   | 1975  | Oui   |
| Stunt Cycle    | `stuntcycle`   | Atari   | 1976  | Oui   |
| TV Basketball  | `tvbasketball` | Midway  | 1974  | Non   |
| Wipe Out       | `wipeout`      | Ramtek  | 1974  | Oui   |

Jeu sans ROM : `pong.dmy`. Jeu avec ROM : `jetfighter.zip`.

## Contrôles

RetroBat configure automatiquement les manettes. Chaque joueur utilise sa propre manette (jusqu'à quatre pour Quadrapong).

<table><thead><tr><th width="315.25">Manette RetroBat</th><th>Borne</th></tr></thead><tbody><tr><td>Croix directionnelle / stick gauche</td><td>Joystick, paddle (raquette)</td></tr><tr><td>SUD</td><td>Bouton 1</td></tr><tr><td>EST</td><td>Bouton 2</td></tr><tr><td>OUEST</td><td>Bouton 3</td></tr><tr><td>L1</td><td>Pièce de 1 dollar</td></tr><tr><td>SELECT</td><td>Pièce</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

Les paddles de Pong ou Breakout étaient des boutons rotatifs. Avec la croix, le paddle se déplace à vitesse fixe ; avec le stick gauche, la vitesse suit l'inclinaison du stick.

La souris peut aussi piloter le paddle du joueur 1 : ouvrez le menu de RetroArch (HOTKEY + SUD), puis **Options du cœur > Input**, et activez **Use Mouse Pointer For Paddle 1**. Les mêmes options règlent la sensibilité des paddles et les DIP switches des bornes.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="269">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="270.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td>Vérifiez le nom du fichier : il doit être exactement celui de la liste (<code>pong.dmy</code>, <code>jetfighter.zip</code>).</td></tr><tr><td>Le jeu rame ou le son grésille</td><td>DICE simule chaque puce de la borne : il demande un processeur rapide. Fermez les autres programmes.</td></tr><tr><td>Pong ne réagit pas au stick</td><td>Le paddle bouge avec le stick gauche ou la croix (haut / bas pour Pong, gauche / droite pour Breakout).</td></tr></tbody></table>
