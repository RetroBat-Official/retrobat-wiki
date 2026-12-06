---
description: Gaelco, S.A.
---

# Gaelco

<div align="left"><figure><img src="../../../.gitbook/assets/image (613).png" alt="" width="341"><figcaption></figcaption></figure></div>

## Présentation

**Gaelco** est un développeur espagnol de jeux d'arcade, installé à Barcelone, connu pour Big Karnak, World Rally ou Radikal Bikers. À partir du milieu des années 1990, Gaelco crée des jeux en 3D sur trois générations de cartes, toutes regroupées dans le système **Gaelco** de RetroBat :

* la carte **Gaelco 3D** (1996-1999), la carte 3D maison de Gaelco : **Speed Up** (1996), **Surf Planet** (1997), **Radikal Bikers** (1998), **Football Power** (1999) ;
* la carte **C82** (1999), distribuée aux États-Unis par Namco : **Rolling Extreme** (1999) ;
* les cartes construites autour d'une puce graphique **PowerVR** (carte Neon 250) : **Smashing Drive** (2000), **ATV Track** (2002), **Gaelco Football** (2002).

RetroBat propose quatre émulateurs : **Odin** (par défaut), un émulateur bas niveau des cartes Gaelco et Hikaru qui fait tourner tous ces jeux, **Demul** pour les jeux PowerVR, et **MAME** (autonome ou core libretro) pour les jeux Gaelco 3D.

{% embed url="https://fr.wikipedia.org/wiki/Gaelco" %}

## En bref

<table><thead><tr><th width="274"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\gaelco</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>odin</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (<code>tms32031.zip</code> pour les jeux Gaelco 3D, voir <a href="gaelco.md#bios">BIOS</a>)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Odin, cores libretro ; Demul et MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro (jeux Gaelco 3D)</td></tr><tr><td><strong>Volants</strong></td><td>Odin (ATV Track, Smashing Drive, Speed Up, Radikal Bikers, Rolling Extreme, Surf Planet)</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                                      | Jeux                                                              | Points forts                                                                                                                                                                                                                | Limites                                                                                            |
| ---------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **odin** (défaut)                              | Tous                                                              | Émulateur bas niveau des cartes Gaelco : commandes réglées par jeu, résolution augmentée, hack écran large, filtres CRT des moniteurs Gaelco, sauvegardes instantanées, volant à retour de force, vibrations de la manette. | Prise en charge des jeux Gaelco récente.                                                           |
| **demul**                                      | PowerVR (Smashing Drive, ATV Track, Gaelco Football)              | Émulateur historique, aussi utilisé pour la Naomi et l'Atomiswave.                                                                                                                                                          | Même disposition des boutons pour tous les jeux. Sauvegardes instantanées non gérées par RetroBat. |
| **libretro: mame**, **mame2016**, **mame2014** | Gaelco 3D (Speed Up, Surf Planet, Radikal Bikers, Football Power) | MAME dans RetroArch : sauvegardes instantanées, jeu en réseau.                                                                                                                                                              | Graphismes imparfaits. `tms32031.zip` nécessaire (voir BIOS).                                      |
| **mame64** (MAME)                              | Gaelco 3D                                                         | MAME autonome.                                                                                                                                                                                                              | Graphismes imparfaits. Sauvegardes instantanées par raccourcis.                                    |

MAME ne fait tourner ni les jeux PowerVR ni Rolling Extreme (marqués non fonctionnels). **En cas de doute, gardez Odin.**

## BIOS

Aucun BIOS n'est nécessaire pour les jeux PowerVR et Rolling Extreme.

Les jeux Gaelco 3D utilisent le fichier `c31boot.bin` (16 384 octets, CRC `bddc2763`). Il est déjà dans un romset non-merged. Sinon, placez **`tms32031.zip`** (ou `tms320c31.zip`, Odin seulement) dans le dossier `bios` ou à côté des jeux dans `roms\gaelco`.

| Fichier                                 | Dossier                 | Pour                        | Obligatoire                        |
| --------------------------------------- | ----------------------- | --------------------------- | ---------------------------------- |
| `tms32031.zip` (contient `c31boot.bin`) | `bios` ou `roms\gaelco` | Jeux Gaelco 3D (Odin, MAME) | Seulement sans romset non-merged   |
| `tms320c31.zip`                         | `bios` ou `roms\gaelco` | Jeux Gaelco 3D (Odin)       | Idem, à la place de `tms32031.zip` |

RetroBat vérifie ces fichiers comme BIOS optionnels.

## Quel format de jeu ?

Les jeux sont des archives `.zip` au format MAME, à garder sans les décompresser et sans les renommer :

<table><thead><tr><th width="136.5">Carte</th><th width="157">Jeu</th><th width="192">Set</th><th>Autres versions (demandent le jeu parent)</th></tr></thead><tbody><tr><td>Gaelco 3D</td><td>Speed Up</td><td><code>speedup</code></td><td><code>speedup21</code>, <code>speedup20</code>, <code>speedup20a</code>, <code>speedup12</code>, <code>speedup10</code></td></tr><tr><td>Gaelco 3D</td><td>Surf Planet</td><td><code>surfplnt</code></td><td><code>surfplnt40</code>, <code>surfplnt31</code>, <code>surfplnt30</code>, <code>surfplnt20</code>, <code>surfplnt12</code>, <code>surfplnt10</code></td></tr><tr><td>Gaelco 3D</td><td>Radikal Bikers</td><td><code>radikalb</code></td><td><code>radikalba</code></td></tr><tr><td>Gaelco 3D</td><td>Football Power</td><td><code>footbpow14</code> (Odin), <code>footbpow</code> (parent dans MAME)</td><td><code>footbpow12</code>, <code>footbpow11</code></td></tr><tr><td>C82</td><td>Rolling Extreme</td><td><code>rollext</code></td><td>—</td></tr><tr><td>PowerVR</td><td>Smashing Drive</td><td><code>smashdrv</code></td><td><code>smashdrvb</code>, <code>smashdrvs</code></td></tr><tr><td>PowerVR</td><td>ATV Track</td><td><code>atvtrack</code></td><td><code>atvtracka</code></td></tr><tr><td>PowerVR</td><td>Gaelco Football</td><td><code>gfootbal</code></td><td>—</td></tr></tbody></table>

Les autres versions ont besoin de leur jeu parent dans le même dossier, sauf avec un romset non-merged.

Rolling Extreme demande le bon dump du fichier `roe.ic17` (CRC `30f51686`). Un ancien romset avec un mauvais dump (CRC `a52bf5a1`) ne démarre pas.

## Contrôles

### Configuration automatique

RetroBat configure automatiquement les manettes pour tous les émulateurs. L'option **AUTOCONFIGURER LES MANETTES** permet de garder sa propre configuration.

Pour tous les jeux : **SELECT** = pièce, **L3** = Service, **R3** = Test. Au clavier : 1 = Start, 5 = pièce, 9 = Service, 0 = Test. Les bornes Gaelco n'ont qu'une entrée de pièce et un bouton Service.

### Odin

Les boutons sont réglés par jeu dans `odin.yml` (`system\resources\inputmapping`, copie modifiable dans `user\inputmapping`) :

<table><thead><tr><th width="226.5">Jeu</th><th>Commandes</th></tr></thead><tbody><tr><td>Speed Up</td><td>Stick gauche : volant ; R2 / L2 : accélérer / freiner ; L1 / R1 : rapport inférieur / supérieur ; OUEST : vue ; croix haut / bas : volume ; START : Start</td></tr><tr><td>Surf Planet</td><td>Stick gauche : planche ; croix haut / bas : volume ; START : Start</td></tr><tr><td>Radikal Bikers</td><td>Stick gauche : guidon ; R2 / L2 : accélérer / freiner ; SUD : lever le guidon ; OUEST : vue ; croix haut / bas : volume ; START : Start</td></tr><tr><td>Football Power, 2 joueurs</td><td>Croix ou stick gauche : déplacements ; SUD, EST : boutons 1, 2 ; stick droit : frapper le ballon ; START : Start</td></tr><tr><td>Rolling Extreme</td><td>Stick gauche : guidon ; L2 / R2 : freins gauche / droit ; L1 / R1 : coups gauche / droit ; OUEST : vue ; croix haut / bas : volume ; START : Start</td></tr><tr><td>Smashing Drive</td><td>Stick gauche : direction ; R2 / L2 : accélérer / freiner ; START : klaxon (Start) ; croix haut / bas : volume</td></tr><tr><td>ATV Track</td><td>Stick gauche : guidon ; R2 : accélérateur ; L2 / R1 : freins gauche / droit ; START : Start</td></tr><tr><td>Gaelco Football, 2 joueurs</td><td>Croix ou stick gauche : déplacements ; SUD, EST, OUEST : boutons 1, 2, 3 ; stick droit : frapper le ballon (tirez d'abord le stick vers vous pour lever le ballon) ; START : Start</td></tr></tbody></table>

Dans Gaelco Football et Football Power, le stick droit sert à frapper : **R3** n'ouvre pas le menu de test, utilisez la touche **0** du clavier.

Options du menu **CONTRÔLES** :

* **ZONE MORTE JOYSTICK** : zone morte des sticks (3 % par défaut).
* **ACTIVER LES VIBRATIONS** : la manette vibre comme la borne, par exemple le siège vibrant d'ATV Track (activé par défaut).
* **SORTIES EXTERNES** : envoie les lampes et la carte de retour de force à des outils externes (Hook Of The Reaper, QMamehook…).
* **GARDER LA CALIBRATION** (expérimental) : ATV Track, Smashing Drive, Speed Up et Rolling Extreme apprennent les plages du volant, des pédales et du guidon à chaque mise sous tension. Avec cette option, ils démarrent avec les plages apprises la dernière fois.
* **TEST/SERVICE SUR L3/R3** : activé par défaut. Désactivé, Test et Service ne sont plus qu'au clavier (0 / 9).

### Demul

Demul (jeux PowerVR seulement) utilise la même disposition pour tous les jeux :

<table><thead><tr><th width="245.25">Bouton de la borne</th><th>Manette</th></tr></thead><tbody><tr><td>Boutons 1 à 4</td><td>SUD, EST, OUEST, NORD</td></tr><tr><td>Boutons 5 à 8</td><td>L1, R1, L2, R2</td></tr><tr><td>Commandes analogiques</td><td>Stick gauche et stick droit</td></tr><tr><td>Direction</td><td>Croix directionnelle</td></tr><tr><td>Start</td><td>START</td></tr></tbody></table>

L'option **CONTRÔLES > ZONE MORTE ANALOGIQUE** règle la zone morte des sticks. **CONTRÔLES > TEST/SERVICE SUR L3/R3** retire Test et Service de la manette.

### MAME

MAME et lr-mame (jeux Gaelco 3D) utilisent les contrôles MAME communs de RetroBat : voir la page MAME. Avec MAME, **R3** / **L3** sont Test / Service (**CONTRÔLES > TEST/SERVICE SUR L3/R3**) ; avec lr-mame, le Test est sur la touche **0** du clavier.

### Volants

Avec Odin, ATV Track, Smashing Drive, Speed Up, Radikal Bikers, Rolling Extreme et Surf Planet se jouent au volant. Activez **VOLANTS DE COURSE > ACTIVER LES VOLANTS** : le volant devient le joueur 1. ATV Track, Smashing Drive, Speed Up et Rolling Extreme ont le retour de force.

* ATV Track : le volant sert de guidon ; la pédale de frein et la palette droite actionnent le frein droit, la palette gauche le frein gauche.
* Radikal Bikers : l'accélérateur de la borne est un bouton, enfoncé quand la pédale d'accélérateur est à mi-course.
* Rolling Extreme : le volant sert de guidon ; la pédale d'accélérateur et la palette droite actionnent le frein droit, la pédale de frein et la palette gauche le frein gauche.
* Surf Planet : le volant incline la planche.
* **ROTATION DU VOLANT** : angle de rotation pour braquer à fond (270° par défaut).
* **FORCE DU RETOUR DE FORCE** : de 50 à 200 %, ou désactivé.
* Les boutons sont réglés par type de volant dans `model3_wheels.yml` (le même fichier que Supermodel). Odin lit d'abord `odin_wheels.yml` s'il existe.

Pour plus de détails sur les volants, voir la page [**Volants**](../../../controleurs/supported-controllers/volants.md).

### Raccourcis

#### **Odin**

<table><thead><tr><th width="195.75">Raccourci</th><th>Action</th><th>Clavier</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Quitter</td><td>Échap</td></tr><tr><td><strong>HOTKEY + SUD</strong></td><td>Menu d'Odin</td><td>F10</td></tr><tr><td><strong>HOTKEY + OUEST</strong></td><td>Sauvegarde instantanée</td><td>F2</td></tr><tr><td><strong>HOTKEY + NORD</strong></td><td>Chargement de la sauvegarde instantanée</td><td>F4</td></tr><tr><td><strong>L3</strong> / <strong>R3</strong></td><td>Service / Test</td><td>9 / 0</td></tr><tr><td>—</td><td>Pause</td><td>P</td></tr><tr><td>—</td><td>Réinitialiser</td><td>Ctrl + R</td></tr><tr><td>—</td><td>Plein écran</td><td>F11 ou Alt + Entrée</td></tr></tbody></table>

Les raccourcis d'Odin restent aussi disponibles à la manette avec le bouton **Guide** : Guide seul = menu, Guide + SELECT = pause, Guide + R1 / L1 = sauvegarde / chargement, Guide + START = quitter. Les touches du clavier sont personnalisables, voir la page [Raccourcis](../../../navigation/hotkeys.md).

#### **Demul**

| Raccourci          | Action                          | Clavier      |
| ------------------ | ------------------------------- | ------------ |
| **HOTKEY + START** | Quitter                         |              |
| **HOTKEY + OUEST** | Sauvegarde instantanée de Demul | F2           |
| **HOTKEY + NORD**  | Chargement instantané de Demul  | F4           |
| **HOTKEY + L3**    | Plein écran                     | Alt + Entrée |

Les sauvegardes instantanées de Demul restent dans Demul : elles n'apparaissent pas dans le gestionnaire de sauvegardes.

#### MAME

lr-mame utilise les raccourcis de RetroArch, MAME autonome les raccourcis communs de RetroBat : voir la page [MAME](mame.md).

## Dossiers

| Contenu                                                               | Dossier                                                                                           |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Odin : NVRAM (réglages et records des bornes)                         | `saves\gaelco\odin`                                                                               |
| Odin : sauvegardes instantanées (gérées par RetroBat)                 | `saves\gaelco\odin\sstates`                                                                       |
| Odin : sauvegardes instantanées (dossier de l'émulateur, une par jeu) | `saves\gaelco\odin\states`                                                                        |
| Odin : configuration                                                  | `emulators\odin\odin.ini`                                                                         |
| Odin : journal (erreurs au lancement)                                 | `emulators\odin\odin.log`                                                                         |
| Odin : correspondance des boutons                                     | `system\resources\inputmapping\odin.yml` (copie modifiable dans `user\inputmapping`)              |
| Odin : boutons des volants                                            | `system\resources\inputmapping\wheels\model3_wheels.yml` (ou `user\inputmapping\odin_wheels.yml`) |
| Demul : NVRAM                                                         | `saves\gaelco\demul`                                                                              |
| Demul : configuration                                                 | `emulators\demul\Demul.ini`, `padDemul.ini`                                                       |
| Cores libretro : sauvegardes instantanées                             | `saves\gaelco\libretro.<core>`                                                                    |
| MAME                                                                  | Voir la page [MAME](mame.md)                                                                      |

## Guides

### Menu Service

Le menu de test de chaque borne donne accès aux réglages du jeu (difficulté, crédits, volume…). **R3** (ou **0** au clavier) ouvre le menu de test, **L3** (ou **9**) s'y déplace. **CONTRÔLES > TEST/SERVICE SUR L3/R3**, activé par défaut, permet de les retirer de la manette.

### Volume des jeux (Odin)

Speed Up, Surf Planet, Radikal Bikers, Rolling Extreme et Smashing Drive règlent leur volume à chaque mise sous tension. Changez-le avec la croix haut / bas pendant la partie.

### Calibration de Rolling Extreme (Odin)

À chaque démarrage, Rolling Extreme apprend la course de son guidon : tournez le guidon (stick gauche ou volant) à fond à gauche, puis à fond à droite, avant de jouer. **CONTRÔLES > GARDER LA CALIBRATION** garde la course apprise la dernière fois.

### Sauvegardes instantanées (Odin)

Odin garde une seule sauvegarde par jeu, remplacée à chaque **HOTKEY + OUEST**. RetroBat copie chaque nouvelle sauvegarde dans un nouvel emplacement : vous les retrouvez toutes dans le gestionnaire de sauvegardes et pouvez lancer le jeu depuis l'une d'elles.

### Autres options utiles

#### Odin

| Option                                           | Effet                                                                                                                                                                                                                                                                        |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RÉSOLUTION INTERNE**                           | Augmente la résolution de rendu (jusqu'à 6x).                                                                                                                                                                                                                                |
| **HACK ÉCRAN LARGE**                             | **16:9** ou **ÉCRAN** (forme de votre écran) : élargit la vue principale du jeu sans étirer l'image, la 2D reste au centre. Ni bezel ni filtre CRT dans ce cas. 4:3 (celui des bornes) par défaut. Tous les jeux du système, mais pas les anciennes versions (`speedup21`…). |
| **RENDU VISUEL > FILTRE CRT**                    | Aspect d'un moniteur Gaelco (28 ou 34 pouces).                                                                                                                                                                                                                               |
| **RENDU VISUEL > ENTRELACEMENT GAELCO 3D**       | Jeux Gaelco 3D : les deux trames sont affichées comme sur la borne (un objet en mouvement apparaît en double). **IMAGE UNIQUE (EXPÉRIMENTAL)** n'affiche l'ancienne trame que là où rien ne bouge.                                                                           |
| **RENDU VISUEL > BORDS DES POLYGONES GAELCO 3D** | Jeux Gaelco 3D au-delà de la résolution native : **LARGES** dessine chaque polygone un peu plus large, comme la carte (moins de jointures, un fin liseré peut apparaître).                                                                                                   |
| **AUDIO > CARTES SON**                           | Caisson de basses des bornes Gaelco, ou haut-parleurs du siège de Speed Up : carte principale seule, mixage (défaut) ou 4 canaux.                                                                                                                                            |
| **AUDIO > COUPURE DU CAISSON DE BASSES**         | Speed Up : le caisson de basses du siège joue les graves sous cette fréquence (120 Hz par défaut), ou tout son son une fois désactivé.                                                                                                                                       |
| **UTILISER LES BEZELS DE L'ÉMULATEUR**           | Bezels du pack Odin-Artwork (à extraire dans `emulators\odin`) au lieu des décorations RetroBat.                                                                                                                                                                             |
| **PILOTES > VIDÉO**                              | OpenGL (défaut) ou Vulkan.                                                                                                                                                                                                                                                   |

#### **Demul**

**RÉSOLUTION INTERNE**, **RAPPORT D'ASPECT** (4:3, 16:9 ou étiré). Demul utilise toujours son ancien plugin graphique pour ces jeux.

## Problèmes connus

| Problème                                                                     | Solution                                                                                          |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Une version d'un jeu (`speedup21`, `atvtracka`, `smashdrvb`…) ne démarre pas | Placez le jeu parent dans `roms\gaelco`, ou utilisez un romset non-merged.                        |
| Un jeu Gaelco 3D ne démarre pas (`c31boot.bin` manquant)                     | Placez `tms32031.zip` dans `bios` ou `roms\gaelco` (voir [BIOS](gaelco.md#bios)).                 |
| Rolling Extreme ne démarre pas                                               | Le fichier `roe.ic17` est un mauvais dump : utilisez un romset avec le bon dump (CRC `30f51686`). |
| Rolling Extreme : le guidon tourne mal                                       | Tournez le guidon à fond des deux côtés à chaque démarrage, ou activez **GARDER LA CALIBRATION**. |
| Un jeu Gaelco 3D ou Rolling Extreme ne démarre pas avec Demul                | Demul ne fait tourner que les jeux PowerVR : utilisez Odin.                                       |
| Un jeu PowerVR ou Rolling Extreme ne démarre pas avec MAME                   | MAME ne fait pas tourner ces jeux : utilisez Odin.                                                |
| Gaelco Football ou Football Power : R3 n'ouvre pas le menu de test           | Le stick droit sert à frapper : utilisez la touche **0** du clavier.                              |
| Odin ne s'affiche pas sur le bon écran                                       | Activez **VIDÉO > DÉSACTIVER PLEIN ÉCRAN**.                                                       |
