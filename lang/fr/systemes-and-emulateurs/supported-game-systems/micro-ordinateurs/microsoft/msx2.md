---
description: Microsoft
---

# MSX2

<div align="left"><figure><img src="../../../../.gitbook/assets/image (832).png" alt="" width="338"><figcaption></figcaption></figure></div>

## Présentation

Le **MSX2** est la deuxième génération de la norme MSX, en 1985. Il garde le Z80 mais apporte le processeur vidéo V9938 (512 couleurs, 128 Ko de mémoire vidéo sur la plupart des machines, 80 colonnes) ; beaucoup de machines ont un lecteur de disquettes. Il lit aussi les jeux MSX.

C'est la génération des grands jeux de Konami sur MSX : Metal Gear, Metal Gear 2: Solid Snake, Vampire Killer, Space Manbow, Snatcher, SD Snatcher… mais aussi Aleste ou Ys.

Les jeux MSX ont leur propre système (`roms\msx1`), comme le MSX2+ (`roms\msx2+`) et le MSX turbo R (`roms\msxturbor`).

{% embed url="https://fr.wikipedia.org/wiki/MSX" %}

## En bref

<table><thead><tr><th width="274"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\msx2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .rom .ri .mx1 .mx2 .dsk .cas .wav .ogv .m3u</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: bluemsx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun avec bluemsx (fournis avec RetroBat) ; openMSX : BIOS des machines</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, openMSX</td></tr><tr><td><strong>RetroAchievements</strong></td><td>core bluemsx</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="126.5">Émulateur</th><th width="121.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: bluemsx</strong> (défaut)</td><td>Tout le monde</td><td>Rien à ajouter (BIOS fournis), cartouches, disquettes et cassettes, jeux sur plusieurs disquettes (<code>.m3u</code>), RetroAchievements, jeu en réseau.</td><td>Pas de laserdisc ni de cassettes <code>.wav</code>.</td></tr><tr><td><strong>openmsx</strong></td><td>Puristes</td><td>Émulation très précise de vraies machines, laserdisc, extensions (FM-PAC, SCC+, MoonSound…), souris, manette Mega Drive.</td><td>BIOS des machines à ajouter. Pas de RetroAchievements ni de <code>.m3u</code>.</td></tr></tbody></table>

**En cas de doute, gardez libretro: bluemsx.**

## BIOS

Avec **bluemsx**, rien à ajouter : ses fichiers sont fournis avec RetroBat dans `bios\Machines` et `bios\Databases` (ne les supprimez pas).

Avec **openMSX**, les BIOS des machines vont dans `bios\openmsx\share\systemroms`. Tous les fichiers sont optionnels et contrôlés par RetroBat ; s'il en manque un pour la machine utilisée, RetroBat affiche son nom au lancement.

| Fichier                   | Utilisé pour                                               | Dossier                         | md5                              |
| ------------------------- | ---------------------------------------------------------- | ------------------------------- | -------------------------------- |
| `nms8245_basic-bios2.rom` | Philips NMS 8245, machine openMSX par défaut               | `bios\openmsx\share\systemroms` | ec3a01c91f24fbddcbcab0ad301bc9ef |
| `nms8245_disk.rom`        | Philips NMS 8245, machine openMSX par défaut               | `bios\openmsx\share\systemroms` | 3525ea046ddedc66991790eeae32acfd |
| `nms8245_disk_1.06.rom`   | Philips NMS 8245, machine openMSX par défaut               | `bios\openmsx\share\systemroms` | 57509815f93e2817d3eb57e20286c7fb |
| `nms8245_msx2sub.rom`     | Philips NMS 8245, machine openMSX par défaut               | `bios\openmsx\share\systemroms` | 248514aba82a0ec7fe2a9106862b05cd |
| `fs-5500_basic-bios2.rom` | National FS-5500F2 (option **MACHINE**)                    | `bios\openmsx\share\systemroms` | 5bf4fdfd3c3ffea3e573b386550cb3fa |
| `fs-5500_disk.rom`        | National FS-5500F2 (option **MACHINE**)                    | `bios\openmsx\share\systemroms` | 86269da485e852d9f581ac27f4ba32ff |
| `fs-5500_kanjibasic.rom`  | National FS-5500F2 (option **MACHINE**)                    | `bios\openmsx\share\systemroms` | afbe6ba903453902540ae988cc89dc7b |
| `fs-5500_kanjifont.rom`   | National FS-5500F2 (option **MACHINE**)                    | `bios\openmsx\share\systemroms` | 090539674630c1338a90a1df943a93e2 |
| `fs-5500_msx2sub.rom`     | National FS-5500F2 (option **MACHINE**)                    | `bios\openmsx\share\systemroms` | dcd5e2388115172f2fb48875b2089dbf |
| `fs-5500_superimp.rom`    | National FS-5500F2 (option **MACHINE**)                    | `bios\openmsx\share\systemroms` | 7eb6ae0fbe9736b20dda8dcbd5064f67 |
| `fmpac.rom`               | Extension FM-PAC (option **EXTENSION DE SLOT**)            | `bios\openmsx\share\systemroms` | 6f69cc8b5ed761b03afd78000dfb0e19 |
| `yrw801.rom`              | Extension MoonSound (option **ACTIVER SUNRISE MOONSOUND**) | `bios\openmsx\share\systemroms` | 42af93619160ef2116416f74a6cb12f2 |

Pour une autre machine choisie avec **ÉMULATION > MACHINE**, ajoutez ses fichiers : RetroBat affiche le nom de celui qui manque.

## Quel format de jeu ?

<table><thead><tr><th width="217.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.rom</strong>, <strong>.ri</strong>, <strong>.mx1</strong>, <strong>.mx2</strong></td><td>Image d'une cartouche.</td></tr><tr><td><strong>.dsk</strong></td><td>Image d'une disquette.</td></tr><tr><td><strong>.cas</strong></td><td>Image d'une cassette.</td></tr><tr><td><strong>.wav</strong></td><td>Enregistrement d'une cassette (openMSX).</td></tr><tr><td><strong>.ogv</strong></td><td>Vidéo d'un laserdisc pour le Pioneer PX-7 (openMSX).</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disquettes d'un jeu, une par ligne (bluemsx).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr></tbody></table>

## Contrôles

RetroBat configure les manettes automatiquement pour tous les émulateurs. Le joystick MSX a deux boutons :

<table><thead><tr><th width="261.5">Manette RetroBat</th><th>Joystick MSX</th></tr></thead><tbody><tr><td>Croix</td><td>Croix</td></tr><tr><td>SUD</td><td>Bouton 1 (tir principal)</td></tr><tr><td>EST</td><td>Bouton 2</td></tr></tbody></table>

Le clavier du PC reste actif : les touches du MSX (F1 à F5, ESPACE, ENTRÉE…) sont sur les mêmes touches du PC. Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

<table><thead><tr><th width="265.25">Option</th><th width="139.5">Émulateur</th><th>Effet</th></tr></thead><tbody><tr><td><strong>CONTRÔLES > TYPE DE CONTRÔLEUR JOUEUR 1 > RETROPAD EN CLAVIER</strong></td><td>core bluemsx</td><td>Pour les jeux qui ne gèrent pas le joystick : croix = flèches du clavier, SUD = ESPACE, EST = ENTRÉE, NORD = CTRL, OUEST = GRAPH.</td></tr><tr><td><strong>CONTRÔLES > TYPE DE JOYSTICK > JOYSTICK MEGADRIVE</strong></td><td>openMSX</td><td>Manette Mega Drive (adaptateur JoyMega) pour les jeux qui la gèrent : SUD = A, EST = B, R1 = C, OUEST = X, NORD = Y, L1 = Z.</td></tr><tr><td><strong>CONTRÔLES > UTILISER LA SOURIS</strong></td><td>openMSX</td><td>Branche une souris sur le port joystick, pour les jeux et logiciels à la souris.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (833).png" alt=""><figcaption></figcaption></figure></div>

### Raccourcis

Le core bluemsx utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

openMSX :

<table><thead><tr><th>Action</th><th width="200.75">Manette</th><th>Clavier</th></tr></thead><tbody><tr><td>Quitter</td><td>HOTKEY + START</td><td><code>ALT</code> + <code>Échap</code></td></tr><tr><td>Pause</td><td>HOTKEY + SUD</td><td><code>ALT</code> + <code>P</code></td></tr><tr><td>Sauvegarde instantanée</td><td>HOTKEY + OUEST</td><td><code>ALT</code> + <code>F2</code></td></tr><tr><td>Chargement</td><td>HOTKEY + NORD</td><td><code>ALT</code> + <code>F3</code></td></tr><tr><td>Retour arrière (2 secondes)</td><td>HOTKEY + Gauche</td><td>—</td></tr><tr><td>Avance rapide (activer / arrêter)</td><td>HOTKEY + Droite</td><td>—</td></tr><tr><td>Plein écran</td><td>—</td><td><code>ALT</code> + <code>F</code></td></tr></tbody></table>

Les touches F1 à F5 restent celles du clavier MSX, utilisées par les jeux : c'est pour cela que les raccourcis clavier d'openMSX passent par `ALT`. L'emplacement de sauvegarde est celui choisi dans le menu des sauvegardes d'EmulationStation.

## Dossiers

<table><thead><tr><th width="344">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>cores libretro : sauvegardes de jeu</td><td><code>saves\msx2</code></td></tr><tr><td>cores libretro : sauvegardes instantanées</td><td><p><code>saves\msx2\libretro.&#x3C;core></code></p><p>(ex. <code>saves\msx2\libretro.bluemsx</code>)</p></td></tr><tr><td>openMSX : sauvegardes instantanées</td><td><code>saves\msx2\openmsx</code></td></tr><tr><td>openMSX : sauvegardes de jeu (SRAM)</td><td><code>bios\openmsx\persistent</code></td></tr><tr><td>bluemsx : fichiers système</td><td><p><code>bios\Machines</code></p><p><code>bios\Databases</code></p></td></tr><tr><td>openMSX : BIOS</td><td><code>bios\openmsx\share\systemroms</code></td></tr><tr><td>openMSX : scripts de manette personnels (<strong>UTILISER LE SCRIPT JOYSTICK UTILISATEUR</strong>)</td><td><code>emulators\openmsx\share\scripts</code> (<code>userjoystick1.tcl</code> à <code>userjoystick3.tcl</code>)</td></tr></tbody></table>

## Guides

### Cartouches, disquettes et cassettes

Les cartouches et les disquettes démarrent toutes seules.

Pour les cassettes :

* avec openMSX, RetroBat lance la cassette automatiquement ;
* avec bluemsx, si le jeu ne démarre pas tout seul, tapez la commande de chargement donnée par le jeu (souvent `RUN"CAS:"` ou `BLOAD"CAS:",R`), puis ENTRÉE.

Si openMSX ne reconnaît pas le type du fichier, choisissez-le avec **ÉMULATION > FORCER LE TYPE DE MÉDIA**.

### Jeux sur plusieurs disquettes

Avec bluemsx, créez un fichier `.m3u` qui liste les disquettes du jeu, une par ligne, et lancez-le à la place des disquettes. Pendant la partie, HOTKEY + L1 éjecte la disquette, HOTKEY + R2 / L2 passe à la suivante / précédente, HOTKEY + L1 la réinsère.

openMSX ne lit pas les `.m3u`.

Exemple `Mon jeu.m3u` :

```
Mon jeu (Disk 1).dsk
Mon jeu (Disk 2).dsk
```

### Choisir la machine

Par défaut, bluemsx émule une machine **MSX2** et openMSX une **Philips NMS 8245**.

* bluemsx : **ÉMULATION > FORCER LE TYPE DE MSX** change de génération, par exemple pour un jeu d'une autre génération mal rangé.
* openMSX : **ÉMULATION > MACHINE** choisit une autre vraie machine (ajoutez ses BIOS). Pour un laserdisc, RetroBat prend la Pioneer PX-7.

## Problèmes connus

<table><thead><tr><th width="331.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>openMSX affiche un fichier BIOS manquant</td><td>Ajoutez le fichier indiqué dans <code>bios\openmsx\share\systemroms</code> (voir <a href="msx2.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>Une cartouche ne démarre pas avec bluemsx</td><td>Essayez openMSX, ou choisissez le type de cartouche avec <strong>ÉMULATION > MAPPER DE CARTOUCHE</strong>.</td></tr><tr><td>Le jeu ne réagit pas à la manette</td><td>Le jeu se joue au clavier : utilisez le clavier du PC ou <strong>RETROPAD EN CLAVIER</strong> (voir <a href="msx2.md#controles"><strong>Contrôles</strong></a>).</td></tr><tr><td>Un <code>.m3u</code>, un <code>.wav</code> ou un <code>.ogv</code> ne se lance pas</td><td><code>.m3u</code> : bluemsx seulement ; <code>.wav</code> et <code>.ogv</code> : openMSX seulement.</td></tr></tbody></table>
