# BennuGD

<div align="left"><figure><img src="../../../.gitbook/assets/image (933).png" alt="" width="188"><figcaption></figcaption></figure></div>

## Présentation

**BennuGD** est un moteur libre pour créer des jeux 2D. Il descend de Fenix, lui-même inspiré de DIV Games Studio, un outil de création de jeux des années 1990. Les jeux s'écrivent dans un langage proche du C, puis sont compilés en un fichier que le moteur exécute. Le jeu BennuGD le plus connu est **Streets of Rage Remake**, un remake amateur de la série de Sega.

Dans RetroBat, BennuGD est un core libretro, portage du moteur d'origine.

{% embed url="https://www.bennugd.org/index.html" %}

## En bref

<table><thead><tr><th width="304"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\bennugd</code></td></tr><tr><td><strong>Extensions</strong></td><td>.dat .dcb</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: bennugd</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="165.25">Émulateur</th><th width="133.25">Pour qui ?</th><th width="139">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: bennugd</strong> (défaut)</td><td>Tout le monde</td><td>Seul moteur du système.</td><td>Pas de sauvegarde instantanée. Seuls les modules d'origine de BennuGD sont présents.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="115.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dcb</strong></td><td>Jeu compilé par BennuGD.</td></tr><tr><td><strong>.dat</strong></td><td>Jeu compilé, sous un autre nom (<code>SorR.dat</code> pour Streets of Rage Remake).</td></tr></tbody></table>

Le fichier du jeu ne suffit pas : il a besoin des autres fichiers du jeu (graphismes, sons, musiques). Copiez **tout le dossier du jeu** dans `roms\bennugd`, par exemple `roms\bennugd\SorR\SorR.dat`.

Si EmulationStation affiche d'autres fichiers `.dat` du dossier, masquez-les dans la liste des jeux.

## Contrôles

RetroBat configure automatiquement les manettes. BennuGD présente chaque manette au jeu comme un joystick (12 boutons et une croix) ; le clavier est aussi transmis.

C'est le jeu qui décide quelle touche fait quoi : si la manette ne répond pas comme prévu, réglez les touches dans le menu d'options du jeu.

### Options

<table><thead><tr><th width="315.25">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>ÉMULATION > LIMITE D'IMAGES</strong></td><td>Force le limiteur d'images, pour un jeu qui tourne trop vite.</td></tr><tr><td><strong>RENDU VISUEL > FILTRE DE MISE À L'ÉCHELLE</strong></td><td>Filtre d'agrandissement de l'image (2X, 2X HQ, lignes de balayage…).</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu          | Dossier       |
| ---------------- | ------------- |
| Captures d'écran | `screenshots` |

## Problèmes connus

<table><thead><tr><th width="332.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td>Il manque des fichiers à côté du <code>.dat</code> ou du <code>.dcb</code> : copiez tout le dossier du jeu.</td></tr><tr><td>Le jeu ne démarre pas, alors que tous ses fichiers sont là</td><td>Il utilise un module qui n'est pas dans le core (seuls les modules d'origine de BennuGD sont présents).</td></tr><tr><td>La manette ne fait rien</td><td>Réglez les touches dans le menu d'options du jeu.</td></tr><tr><td>Le jeu tourne trop vite</td><td>Activez <strong>LIMITE D'IMAGES</strong>.</td></tr></tbody></table>
