---
description: Atari
---

# Lynx

<div align="left"><figure><img src="../../../../.gitbook/assets/image (824).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Présentation

La **Lynx** est la console portable d'Atari, sortie en 1989, conçue par Epyx (les créateurs de l'Amiga). C'est la première portable à écran couleur rétroéclairé. Elle peut se tenir dans les deux sens (pour les gauchers), et jusqu'à 8 consoles se relient par le câble **ComLynx** pour jouer à plusieurs. Elle est arrêtée en 1995.

Sa ludothèque compte environ 80 jeux : California Games, Chip's Challenge, Blue Lightning, Klax, Gauntlet: The Third Encounter, Rampart, Todd's Adventures in Slime World, Shanghai, Warbirds, Ninja Gaiden…

{% embed url="https://fr.wikipedia.org/wiki/Atari_Lynx" %}

## En bref

<table><thead><tr><th width="284"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\lynx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.lnx .o .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mednafen_lynx</td></tr><tr><td><strong>BIOS</strong></td><td><code>lynxboot.img</code> (obligatoire, sauf pour handy)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, BizHawk, Mednafen (raccourcis)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro mednafen_lynx et gearlynx</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="161.5">Émulateur</th><th width="166.75">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mednafen_lynx</strong> (défaut)</td><td>Tout le monde</td><td>Beetle Lynx (Handy dans Mednafen) : très compatible, rotation automatique des jeux verticaux, 60 Hz forcé possible, RetroAchievements.</td><td>BIOS obligatoire.</td></tr><tr><td><strong>libretro: handy</strong></td><td>Utilisateurs de Handy</td><td>Démarre sans BIOS, effet de rémanence de l'écran LCD, couleurs 24 bits.</td><td>Pas de jeu en réseau.</td></tr><tr><td><strong>libretro: holani</strong></td><td>Curieux</td><td>Émulateur récent et précis.</td><td>Pas d'options. Pas de jeu en réseau.</td></tr><tr><td><strong>libretro: gearlynx</strong></td><td>Jeu à plusieurs</td><td>ComLynx : 2 à 4 consoles reliées sur un seul écran, une manette par joueur.</td><td>BIOS obligatoire. En ComLynx : ni sauvegardes instantanées ni succès.</td></tr><tr><td><strong>mednafen</strong></td><td>Utilisateurs de Mednafen</td><td>Émulateur autonome, filtre audio.</td><td>Sauvegardes instantanées par raccourcis.</td></tr><tr><td><strong>bizhawk: Handy</strong></td><td>Utilisateurs de BizHawk</td><td>RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.</td><td>—</td></tr></tbody></table>

**En cas de doute, gardez libretro: mednafen\_lynx.**

## BIOS

<table><thead><tr><th width="136">Fichier</th><th width="79">Dossier</th><th width="322.25">MD5</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>lynxboot.img</code></td><td><code>bios</code></td><td>fcd403db69f54290b51035d82f835e7b</td><td>Tous les émulateurs (facultatif pour handy)</td></tr></tbody></table>

Le fichier doit porter exactement ce nom.

## Quel format de jeu ?

<table><thead><tr><th width="190.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.lnx</strong></td><td>Image d'une cartouche avec un en-tête (nom du jeu, taille, sens de l'écran). Préférez ce format.</td></tr><tr><td><strong>.o</strong></td><td>Programme homebrew.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs.

<table><thead><tr><th width="250.25">Manette RetroBat</th><th>Lynx</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>L1</td><td>Option 1</td></tr><tr><td>R1</td><td>Option 2</td></tr><tr><td>START</td><td>Pause</td></tr><tr><td>SELECT</td><td>Tourner l'écran (handy, et mednafen_lynx avec la rotation sur <strong>MANUEL</strong>)</td></tr></tbody></table>

Les jeux verticaux (Gauntlet: The Third Encounter, Klax…) se jouent console tournée : mednafen\_lynx, handy et gearlynx tournent l'écran et les commandes tout seuls (réglage par défaut de **ROTATION DE L'ÉCRAN**).

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. Mednafen et BizHawk utilisent les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="336.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\lynx</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>Cores libretro : sauvegardes des jeux</td><td><code>saves\lynx</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><p><code>saves\lynx\libretro.&#x3C;core></code></p><p>(ex. <code>saves\lynx\libretro.mednafen_lynx</code>)</p></td></tr><tr><td>Mednafen : sauvegardes instantanées</td><td><code>saves\lynx\mednafen\sstates</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\lynx\bizhawk</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\lynx\bizhawk\sstates\Handy</code></td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\bizhawk\lynx</code></p></td></tr></tbody></table>

## Guides

### Jouer à plusieurs (ComLynx)

Avec **libretro: gearlynx**, **ÉMULATION > NOMBRE DE JOUEURS (COMLYNX)** relie 2, 3 ou 4 consoles sur le même écran, une manette par joueur. **VIDÉO > POSITIONNEMENT DES ÉCRANS** choisit la disposition (**GRILLE**, **DE GAUCHE À DROITE**, **DE HAUT EN BAS**). Les jeux doivent gérer le ComLynx (Checkered Flag, Slime World, Warbirds, Xybots…). En ComLynx, le core désactive les sauvegardes instantanées et les succès, et RetroBat retire les décorations.



### Écran à 75 Hz

La Lynx affiche 75 images par seconde. Sur un écran à 60 Hz, le défilement peut saccader : **VIDÉO > FORCER 60HZ** (mednafen\_lynx) le rend fluide.

### Autres options utiles

<table><thead><tr><th width="207">Émulateur</th><th width="252.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td>mednafen_lynx, handy, gearlynx</td><td><strong>VIDÉO > ROTATION DE L'ÉCRAN</strong></td><td>Force le sens de l'écran.</td></tr><tr><td>handy</td><td><strong>RENDU VISUEL > EFFET DE RÉMANENCE</strong></td><td>Reproduit le flou de l'écran LCD d'origine.</td></tr><tr><td>Mednafen</td><td><strong>AUDIO > FILTRE AUDIO</strong></td><td>Adoucit le son aigu de certains jeux.</td></tr><tr><td>Mednafen</td><td><strong>CONTRÔLES > PIVOTER LA CROIX DIRECTIONNELLE</strong></td><td>Tourne la croix avec l'écran.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="339">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas, écran noir</td><td><code>lynxboot.img</code> manque dans <code>bios</code>, ou il n'a pas exactement ce nom. handy démarre sans.</td></tr><tr><td>Le jeu est couché ou les commandes sont dans le mauvais sens</td><td>Réglez <strong>VIDÉO > ROTATION DE L'ÉCRAN</strong>, ou appuyez sur SELECT (handy).</td></tr><tr><td>Pas de succès ni de sauvegarde instantanée avec gearlynx</td><td>Le ComLynx est activé : remettez <strong>NOMBRE DE JOUEURS (COMLYNX)</strong> par défaut.</td></tr></tbody></table>
