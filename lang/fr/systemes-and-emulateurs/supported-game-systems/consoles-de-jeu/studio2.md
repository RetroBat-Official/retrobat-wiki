---
description: RCA
---

# RCA Studio II

<div align="left"><figure><picture><source srcset="../../../.gitbook/assets/studio2-w.png" media="(prefers-color-scheme: dark)"><img src="../../../.gitbook/assets/image (879).png" alt="" width="375"></picture><figcaption></figcaption></figure></div>

## Présentation

La **RCA Studio II** est une console de salon sortie aux États-Unis en janvier 1977 par RCA, à 149,95 dollars. Elle est née des travaux de l'ingénieur Joseph Weisbecker, qui avait conçu chez RCA le microprocesseur COSMAC 1802. C'est l'une des toutes premières consoles à cartouches programmables, juste après la Fairchild Channel F.

La console n'a pas de manettes : deux claviers de dix touches (0 à 9) sont intégrés au boîtier, un par joueur. L'image est en noir et blanc, en 64 × 32 points, à une époque où la concurrence passait à la couleur. Cinq jeux sont intégrés à la console (Addition, Bowling, Doodle, Freeway, Patterns), et RCA a sorti une dizaine de cartouches : Space War, Tennis / Squash, Baseball, Speedway / Tag, Gunfighter / Moonship Battle, Blackjack, Bingo…

Les ventes ont été faibles et RCA a arrêté la console après Noël 1977. Des versions compatibles, avec manettes détachables, ont été vendues en Europe et en Australie sous le nom **MPT-02**, dont le **Jeu TV Programmable** de Hanimex en France.

{% embed url="https://fr.wikipedia.org/wiki/RCA_Studio_II" %}

## En bref

<table><thead><tr><th width="285.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\studio2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.st2 .bin .rom .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>studio2.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

Les deux émulateurs sont MAME : ils lisent les mêmes jeux et les mêmes BIOS.

<table><thead><tr><th width="145.25">Émulateur</th><th width="139">Pour qui ?</th><th width="239.75">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Sauvegardes instantanées, jeu en réseau, shaders et options de RetroArch.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, avec son propre menu.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="137.75">Fichier</th><th width="153.5">Dossier</th><th width="303">Contenu</th><th>Obligatoire</th></tr></thead><tbody><tr><td><code>studio2.zip</code></td><td><code>bios</code></td><td>ROM de la console : <code>84932.ic11</code>, <code>84933.ic12</code>, <code>85456.ic13</code>, <code>85457.ic14</code></td><td>Oui</td></tr><tr><td><code>studio2.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME (softlist), pour les jeux en <code>.zip</code> / <code>.7z</code></td><td>Livré avec RetroBat</td></tr></tbody></table>

RetroBat vérifie la présence de ces deux fichiers (vérification des BIOS manquants).

Contenu de `studio2.zip` (CRC32 de MAME) :

```
studio2.zip
- 84932.ic11  283b7e65
- 84933.ic12  a396b77c
- 85456.ic13  d25cf97f
- 85457.ic14  74aa724f
```

## Quel format de jeu ?

<table><thead><tr><th width="162.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche au format MAME (liste de logiciels <code>studio2</code>). Le nom du fichier doit être celui de MAME, sans le changer : par exemple <code>tennis.zip</code> pour Tennis / Squash, <code>spacewar.zip</code> pour Space War. RetroBat donne ce nom à MAME, qui retrouve la cartouche dans sa liste.</td></tr><tr><td><strong>.st2</strong>, <strong>.bin</strong>, <strong>.rom</strong></td><td>Copie brute d'une cartouche (<code>.st2</code> : format de l'émulateur Emma 02). Le fichier est passé tel quel à MAME, son nom n'a pas d'importance.</td></tr></tbody></table>

La liste de MAME contient les cartouches de RCA, celles des clones MPT-02 et une quinzaine de jeux amateurs récents (Asteroids, Berzerk, Combat, Invaders, Kaboom, Pacman…).

## Contrôles

RetroBat configure automatiquement les manettes pour les deux émulateurs : une manette par joueur, chacune remplace le clavier de dix touches de son joueur.

Les touches du clavier de la Studio II sont disposées ainsi :

```
1  2  3
4  5  6
7  8  9
   0
```

La croix reprend les touches 2, 4, 6 et 8, qui servent de directions dans la plupart des jeux. Les boutons reprennent les autres touches :

<table><thead><tr><th width="310.25">Manette RetroBat</th><th>Studio II</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Touches <strong>2</strong> (haut), <strong>4</strong> (gauche), <strong>6</strong> (droite), <strong>8</strong> (bas)</td></tr><tr><td>SUD</td><td>Touche <strong>5</strong></td></tr><tr><td>EST</td><td>Touche <strong>0</strong></td></tr><tr><td>OUEST</td><td>Touche <strong>1</strong></td></tr><tr><td>NORD</td><td>Touche <strong>3</strong></td></tr><tr><td>L1</td><td>Touche <strong>7</strong></td></tr><tr><td>R1</td><td>Touche <strong>9</strong></td></tr><tr><td>L2, R2 (manette 1)</td><td>Touches <strong>5</strong> et <strong>0</strong> du clavier du joueur 2, pour les jeux qui les demandent en solo</td></tr><tr><td>START (manette 1)</td><td><strong>Clear</strong></td></tr></tbody></table>

Avant de jouer, la plupart des jeux demandent d'appuyer sur une touche pour choisir une variante ou le nombre de joueurs (par exemple 1 ou 2). La notice de la cartouche indique les touches.

### Clavier

Le clavier du PC fonctionne aussi :

<table><thead><tr><th width="307.75">Clavier du PC</th><th>Studio II</th></tr></thead><tbody><tr><td>Q W E / A S D / Z X C, Alt gauche</td><td>Joueur 1 : touches 1 à 9, puis 0</td></tr><tr><td>Pavé numérique</td><td>Joueur 2 : touches 0 à 9</td></tr><tr><td>F3</td><td>Clear</td></tr></tbody></table>

### Raccourcis

**libretro: mame** utilise les raccourcis de RetroArch, **mame64** les raccourcis communs de RetroBat. Pour plus de détails, voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

Avec **libretro: mame**, **START + SUD** ouvre le menu de MAME.

## Dossiers

<table><thead><tr><th width="360.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>libretro: mame : sauvegardes instantanées</td><td><code>saves\studio2\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr><tr><td>MAME, libretro: mame : configuration des touches</td><td><code>saves\mame\cfg</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Autres options utiles

<table><thead><tr><th width="160.75">Émulateur</th><th width="234.25">Option</th><th>Effet</th></tr></thead><tbody><tr><td>libretro: mame, mame64</td><td><strong>ÉMULATION > FORCER LA SOFTWARELIST</strong></td><td><strong>Cartouches RCA Studio II</strong> : passe tous les jeux par la liste de MAME, même un <code>.bin</code>. À laisser sur <strong>NON</strong> : RetroBat choisit tout seul selon le format du jeu.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="331.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Un jeu <code>.zip</code> ne démarre pas</td><td>Le fichier n'a pas le nom de la cartouche dans MAME. Renommez-le (par exemple <code>tennis.zip</code>), ou extrayez la ROM et gardez-la en <code>.bin</code>.</td></tr><tr><td>Aucun jeu ne démarre</td><td>Le BIOS manque : ajoutez <code>studio2.zip</code> dans le dossier <code>bios</code>.</td></tr><tr><td>Avec libretro: mame, le menu de MAME s'ouvre en jeu, et le jeu reçoit Clear et la touche 5</td><td>START + SUD est le raccourci du menu de MAME : n'appuyez pas sur ces deux boutons ensemble en jouant.</td></tr></tbody></table>
