---
description: Microsoft
---

# MSX turbo R

<div align="left"><figure><img src="../../../../.gitbook/assets/image (836).png" alt="" width="326"><figcaption></figcaption></figure></div>

## Présentation

Le **MSX turbo R** est la dernière génération de la norme MSX, en 1990, avec deux machines Panasonic vendues au Japon : la FS-A1ST, puis la FS-A1GT en 1991 (avec MIDI). Son processeur R800 est bien plus rapide que le Z80, qu'il garde pour la compatibilité, et il ajoute un son PCM. Il lit aussi les jeux MSX, MSX2 et MSX2+.

Quelques jeux ont été faits pour lui, comme Illusion City ; d'autres jeux plus anciens tournent plus vite dessus.

Les autres générations ont leur propre système : **MSX** (`roms\msx1`), **MSX2** (`roms\msx2`) et **MSX2+** (`roms\msx2+`).

{% embed url="https://fr.wikipedia.org/wiki/MSX" %}

## En bref

<table><thead><tr><th width="265.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\msxturbor</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .rom .ri .mx1 .mx2 .dsk .cas .wav .ogv .m3u</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: bluemsx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun avec bluemsx (fournis avec RetroBat) ; openMSX : BIOS des machines</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, openMSX</td></tr><tr><td><strong>RetroAchievements</strong></td><td>core bluemsx</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="110">Émulateur</th><th width="110.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: bluemsx</strong> (défaut)</td><td>Tout le monde</td><td>Rien à ajouter (BIOS fournis), cartouches, disquettes et cassettes, jeux sur plusieurs disquettes (<code>.m3u</code>), RetroAchievements, jeu en réseau.</td><td>Pas de laserdisc ni de cassettes <code>.wav</code>.</td></tr><tr><td><strong>openmsx</strong></td><td>Puristes</td><td>Émulation très précise de vraies machines, laserdisc, extensions (FM-PAC, SCC+, MoonSound…), souris, manette Mega Drive.</td><td>BIOS des machines à ajouter. Pas de RetroAchievements ni de <code>.m3u</code>.</td></tr></tbody></table>

**En cas de doute, gardez libretro: bluemsx.**

## BIOS

Avec **bluemsx**, rien à ajouter : ses fichiers sont fournis avec RetroBat dans `bios\Machines` et `bios\Databases` (ne les supprimez pas).

Avec **openMSX**, les BIOS des machines vont dans `bios\openmsx\share\systemroms`. Tous les fichiers sont optionnels et contrôlés par RetroBat ; s'il en manque un pour la machine utilisée, RetroBat affiche son nom au lancement.

| Fichier                     | Utilisé pour                                                                                          | Dossier                         | md5                              |
| --------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------- | -------------------------------- |
| `fs-a1gt_firmware.rom`      | Panasonic FS-A1GT, machine openMSX par défaut                                                         | `bios\openmsx\share\systemroms` | af17a344bcc177b97a4888c4c559f3ae |
| `fs-a1gt_kanjifont.rom`     | Panasonic FS-A1GT, machine openMSX par défaut                                                         | `bios\openmsx\share\systemroms` | acf53887c2d2783dc059a9b442c86b90 |
| `fs-a1wsx_basic-bios2p.rom` | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | c5c26c3e8bc6c485424818057f0507b9 |
| `fs-a1wsx_disk.rom`         | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | 00aa02b6077de40a0b51d71a3c3e1d5f |
| `fs-a1wsx_firmware.rom`     | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | fa8e7d4b999af058fe2864a5f2e014ec |
| `fs-a1wsx_fmbasic.rom`      | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | 0c40e7db1c1fcc2405e4d0cdd215adb4 |
| `fs-a1wsx_kanjibasic.rom`   | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | 9dfdebfaa6b547222a40aab8bb2e29f8 |
| `fs-a1wsx_kanjifont.rom`    | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | acf53887c2d2783dc059a9b442c86b90 |
| `fs-a1wsx_msx2psub.rom`     | Panasonic FS-A1WSX, prise par openMSX pour les cassettes (la FS-A1GT n'a pas de lecteur de cassettes) | `bios\openmsx\share\systemroms` | 7c8243c71d8f143b2531f01afa6a05dc |
| `fmpac.rom`                 | Extension FM-PAC (option **EXTENSION DE SLOT**)                                                       | `bios\openmsx\share\systemroms` | 6f69cc8b5ed761b03afd78000dfb0e19 |
| `yrw801.rom`                | Extension MoonSound (option **ACTIVER SUNRISE MOONSOUND**)                                            | `bios\openmsx\share\systemroms` | 42af93619160ef2116416f74a6cb12f2 |

Pour une autre machine choisie avec **ÉMULATION > MACHINE**, ajoutez ses fichiers : RetroBat affiche le nom de celui qui manque.

## Quel format de jeu ?

<table><thead><tr><th width="250.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.rom</strong>, <strong>.ri</strong>, <strong>.mx1</strong>, <strong>.mx2</strong></td><td>Image d'une cartouche.</td></tr><tr><td><strong>.dsk</strong></td><td>Image d'une disquette.</td></tr><tr><td><strong>.cas</strong></td><td>Image d'une cassette.</td></tr><tr><td><strong>.wav</strong></td><td>Enregistrement d'une cassette (openMSX).</td></tr><tr><td><strong>.ogv</strong></td><td>Vidéo d'un laserdisc pour le Pioneer PX-7 (openMSX).</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disquettes d'un jeu, une par ligne (bluemsx).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr></tbody></table>

## Contrôles

RetroBat configure les manettes automatiquement pour tous les émulateurs. Le joystick MSX a deux boutons :

<table><thead><tr><th width="211.5">Manette RetroBat</th><th>Joystick MSX</th></tr></thead><tbody><tr><td>Croix</td><td>Croix</td></tr><tr><td>SUD</td><td>Bouton 1 (tir principal)</td></tr><tr><td>EST</td><td>Bouton 2</td></tr></tbody></table>

Le clavier du PC reste actif : les touches du MSX (F1 à F5, ESPACE, ENTRÉE…) sont sur les mêmes touches du PC. Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

<table><thead><tr><th width="264">Option</th><th width="128.25">Émulateur</th><th>Effet</th></tr></thead><tbody><tr><td><strong>CONTRÔLES > TYPE DE CONTRÔLEUR JOUEUR 1 > RETROPAD EN CLAVIER</strong></td><td>core bluemsx</td><td>Pour les jeux qui ne gèrent pas le joystick : croix = flèches du clavier, SUD = ESPACE, EST = ENTRÉE, NORD = CTRL, OUEST = GRAPH.</td></tr><tr><td><strong>CONTRÔLES > TYPE DE JOYSTICK > JOYSTICK MEGADRIVE</strong></td><td>openMSX</td><td>Manette Mega Drive (adaptateur JoyMega) pour les jeux qui la gèrent : SUD = A, EST = B, R1 = C, OUEST = X, NORD = Y, L1 = Z.</td></tr><tr><td><strong>CONTRÔLES > UTILISER LA SOURIS</strong></td><td>openMSX</td><td>Branche une souris sur le port joystick, pour les jeux et logiciels à la souris.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (837).png" alt=""><figcaption></figcaption></figure></div>

### Raccourcis

Le core bluemsx utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

openMSX :

<table><thead><tr><th width="235.75">Action</th><th width="183.25">Manette</th><th>Clavier</th></tr></thead><tbody><tr><td>Quitter</td><td>HOTKEY + START</td><td><code>ALT</code> + <code>Échap</code></td></tr><tr><td>Pause</td><td>HOTKEY + SUD</td><td><code>ALT</code> + <code>P</code></td></tr><tr><td>Sauvegarde instantanée</td><td>HOTKEY + OUEST</td><td><code>ALT</code> + <code>F2</code></td></tr><tr><td>Chargement</td><td>HOTKEY + NORD</td><td><code>ALT</code> + <code>F3</code></td></tr><tr><td>Retour arrière (2 secondes)</td><td>HOTKEY + Gauche</td><td>—</td></tr><tr><td>Avance rapide (activer / arrêter)</td><td>HOTKEY + Droite</td><td>—</td></tr><tr><td>Plein écran</td><td>—</td><td><code>ALT</code> + <code>F</code></td></tr></tbody></table>

Les touches F1 à F5 restent celles du clavier MSX, utilisées par les jeux : c'est pour cela que les raccourcis clavier d'openMSX passent par `ALT`. L'emplacement de sauvegarde est celui choisi dans le menu des sauvegardes d'EmulationStation.

## Dossiers

<table><thead><tr><th width="322.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>cores libretro : sauvegardes de jeu</td><td><code>saves\msxturbor</code></td></tr><tr><td>cores libretro : sauvegardes instantanées</td><td><p><code>saves\msxturbor\libretro.&#x3C;core></code></p><p>(ex. <code>saves\msxturbor\libretro.bluemsx</code>)</p></td></tr><tr><td>openMSX : sauvegardes instantanées</td><td><code>saves\msxturbor\openmsx</code></td></tr><tr><td>openMSX : sauvegardes de jeu (SRAM)</td><td><code>bios\openmsx\persistent</code></td></tr><tr><td>bluemsx : fichiers système</td><td><p><code>bios\Machines</code></p><p><code>bios\Databases</code></p></td></tr><tr><td>openMSX : BIOS</td><td><code>bios\openmsx\share\systemroms</code></td></tr><tr><td>openMSX : scripts de manette personnels (<strong>UTILISER LE SCRIPT JOYSTICK UTILISATEUR</strong>)</td><td><code>emulators\openmsx\share\scripts</code> (<code>userjoystick1.tcl</code> à <code>userjoystick3.tcl</code>)</td></tr></tbody></table>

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

Par défaut, bluemsx émule une machine **MSXturboR** et openMSX une **Panasonic FS-A1GT**.

* bluemsx : **ÉMULATION > FORCER LE TYPE DE MSX** change de génération, par exemple pour un jeu d'une autre génération mal rangé.
* openMSX : **ÉMULATION > MACHINE** choisit une autre vraie machine (ajoutez ses BIOS). Pour une cassette, RetroBat prend la Panasonic FS-A1WSX (la FS-A1GT n'a pas de lecteur de cassettes) ; pour un laserdisc, la Pioneer PX-7.

## Problèmes connus

<table><thead><tr><th width="295.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>openMSX affiche un fichier BIOS manquant</td><td>Ajoutez le fichier indiqué dans <code>bios\openmsx\share\systemroms</code> (voir <a href="msxturbor.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>Une cartouche ne démarre pas avec bluemsx</td><td>Essayez openMSX, ou choisissez le type de cartouche avec <strong>ÉMULATION > MAPPER DE CARTOUCHE</strong>.</td></tr><tr><td>Le jeu ne réagit pas à la manette</td><td>Le jeu se joue au clavier : utilisez le clavier du PC ou <strong>RETROPAD EN CLAVIER</strong> (voir <a href="msxturbor.md#controles"><strong>Contrôles</strong></a>).</td></tr><tr><td>Un <code>.m3u</code>, un <code>.wav</code> ou un <code>.ogv</code> ne se lance pas</td><td><code>.m3u</code> : bluemsx seulement ; <code>.wav</code> et <code>.ogv</code> : openMSX seulement.</td></tr></tbody></table>
