---
description: Microsoft
---

# MSX

<div align="left"><figure><img src="../../../../.gitbook/assets/image (830).png" alt="" width="278"><figcaption></figcaption></figure></div>

## Présentation

Le **MSX** est une norme d'ordinateur familial définie en 1983 par Microsoft et ASCII Corporation (Kazuhiko Nishi). Les machines sont fabriquées par de nombreuses marques (Sony, Panasonic / National, Philips, Toshiba, Yamaha, Sanyo, Canon…) et partagent le même matériel : processeur Z80 à 3,58 MHz, processeur vidéo TMS9918 et puce sonore AY-3-8910. Le MSX a surtout réussi au Japon, mais aussi aux Pays-Bas, en Espagne, en Amérique du Sud et au Moyen-Orient.

Les jeux sortent sur cartouche, cassette et disquette. Konami y a publié beaucoup de ses classiques : Knightmare, Nemesis (Gradius), The Maze of Galious, King's Valley, Penguin Adventure…

Les générations suivantes ont leur propre système : **MSX2** (`roms\msx2`), **MSX2+** (`roms\msx2+`) et **MSX turbo R** (`roms\msxturbor`).

{% embed url="https://fr.wikipedia.org/wiki/MSX" %}

## En bref

<table><thead><tr><th width="271.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\msx1</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .rom .ri .mx1 .mx2 .dsk .cas .wav .ogv .m3u</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: bluemsx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun avec bluemsx (fournis avec RetroBat) ; openMSX : BIOS des machines</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, openMSX</td></tr><tr><td><strong>RetroAchievements</strong></td><td>core bluemsx</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="149">Émulateur</th><th width="144.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: bluemsx</strong> (défaut)</td><td>Tout le monde</td><td>Rien à ajouter (BIOS fournis), cartouches, disquettes et cassettes, jeux sur plusieurs disquettes (<code>.m3u</code>), RetroAchievements, jeu en réseau.</td><td>Pas de laserdisc ni de cassettes <code>.wav</code>.</td></tr><tr><td><strong>libretro: fbneo</strong></td><td>Utilisateurs de FBNeo</td><td>Jeux en cartouche du set MSX de FBNeo, jeu en réseau.</td><td>Jeux au format FBNeo seulement, BIOS <code>msx.zip</code> à ajouter.</td></tr><tr><td><strong>openmsx</strong></td><td>Puristes</td><td>Émulation très précise de vraies machines, laserdisc, extensions (FM-PAC, SCC+, MoonSound…), souris, manette Mega Drive.</td><td>BIOS des machines à ajouter. Pas de RetroAchievements ni de <code>.m3u</code>.</td></tr></tbody></table>

**En cas de doute, gardez libretro: bluemsx.**

## BIOS

Avec **bluemsx**, rien à ajouter : ses fichiers sont fournis avec RetroBat dans `bios\Machines` et `bios\Databases` (ne les supprimez pas).

Avec **openMSX**, les BIOS des machines vont dans `bios\openmsx\share\systemroms`. Tous les fichiers sont optionnels et contrôlés par RetroBat ; s'il en manque un pour la machine utilisée, RetroBat affiche son nom au lancement.

Avec **fbneo**, le BIOS `msx.zip` (au format FBNeo) va dans `bios\fbneo` ou à côté des jeux, dans `roms\msx1`.

| Fichier                   | Utilisé pour                                                                             | Dossier                         | md5                              |
| ------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------- | -------------------------------- |
| `vg8020_basic-bios1.rom`  | Philips VG-8020, machine openMSX par défaut                                              | `bios\openmsx\share\systemroms` | a0452dbf5ace7d2e49d0a8029efed09a |
| `fs-a1gt_firmware.rom`    | Panasonic FS-A1GT, prise par openMSX pour les disquettes (la VG-8020 n'a pas de lecteur) | `bios\openmsx\share\systemroms` | af17a344bcc177b97a4888c4c559f3ae |
| `fs-a1gt_kanjifont.rom`   | Panasonic FS-A1GT, prise par openMSX pour les disquettes (la VG-8020 n'a pas de lecteur) | `bios\openmsx\share\systemroms` | acf53887c2d2783dc059a9b442c86b90 |
| `px-7_basic-bios1.rom`    | Pioneer PX-7, prise par openMSX pour le laserdisc (`.ogv`)                               | `bios\openmsx\share\systemroms` | 9218f6dd89f7ba01e3090d44721b4260 |
| `px-7_pbasic.rom`         | Pioneer PX-7, prise par openMSX pour le laserdisc (`.ogv`)                               | `bios\openmsx\share\systemroms` | 281809cafe63437fc4bffb3033fbd0db |
| `cf-3300_basic-bios1.rom` | National CF-3300 (option **MACHINE**)                                                    | `bios\openmsx\share\systemroms` | f873f1260b14f1468fa118778ae1c3d2 |
| `cf-3300_disk.rom`        | National CF-3300 (option **MACHINE**)                                                    | `bios\openmsx\share\systemroms` | 318b6aa76da71c54ccad7734356e1902 |
| `fmpac.rom`               | Extension FM-PAC (option **EXTENSION DE SLOT**)                                          | `bios\openmsx\share\systemroms` | 6f69cc8b5ed761b03afd78000dfb0e19 |
| `yrw801.rom`              | Extension MoonSound (option **ACTIVER SUNRISE MOONSOUND**)                               | `bios\openmsx\share\systemroms` | 42af93619160ef2116416f74a6cb12f2 |
| `msx.zip`                 | BIOS MSX pour le core fbneo                                                              | `bios\fbneo`                    | —                                |

Pour une autre machine choisie avec **ÉMULATION > MACHINE**, ajoutez ses fichiers : RetroBat affiche le nom de celui qui manque.

## Quel format de jeu ?

<table><thead><tr><th width="237.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.rom</strong>, <strong>.ri</strong>, <strong>.mx1</strong>, <strong>.mx2</strong></td><td>Image d'une cartouche.</td></tr><tr><td><strong>.dsk</strong></td><td>Image d'une disquette.</td></tr><tr><td><strong>.cas</strong></td><td>Image d'une cassette.</td></tr><tr><td><strong>.wav</strong></td><td>Enregistrement d'une cassette (openMSX).</td></tr><tr><td><strong>.ogv</strong></td><td>Vidéo d'un laserdisc pour le Pioneer PX-7 (openMSX).</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disquettes d'un jeu, une par ligne (bluemsx).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr></tbody></table>

Pour fbneo, le jeu doit être au format du set MSX de FBNeo (`.zip`).

## Contrôles

RetroBat configure les manettes automatiquement pour tous les émulateurs. Le joystick MSX a deux boutons :

| Manette RetroBat | Joystick MSX             |
| ---------------- | ------------------------ |
| Croix            | Croix                    |
| SUD              | Bouton 1 (tir principal) |
| EST              | Bouton 2                 |

Le clavier du PC reste actif : les touches du MSX (F1 à F5, ESPACE, ENTRÉE…) sont sur les mêmes touches du PC. Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

<table><thead><tr><th width="284">Option</th><th width="149.5">Émulateur</th><th>Effet</th></tr></thead><tbody><tr><td><strong>CONTRÔLES > TYPE DE CONTRÔLEUR JOUEUR 1 > RETROPAD EN CLAVIER</strong></td><td>core bluemsx</td><td>Pour les jeux qui ne gèrent pas le joystick : croix = flèches du clavier, SUD = ESPACE, EST = ENTRÉE, NORD = CTRL, OUEST = GRAPH.</td></tr><tr><td><strong>CONTRÔLES > TYPE DE JOYSTICK > JOYSTICK MEGADRIVE</strong></td><td>openMSX</td><td>Manette Mega Drive (adaptateur JoyMega) pour les jeux qui la gèrent : SUD = A, EST = B, R1 = C, OUEST = X, NORD = Y, L1 = Z.</td></tr><tr><td><strong>CONTRÔLES > UTILISER LA SOURIS</strong></td><td>openMSX</td><td>Branche une souris sur le port joystick, pour les jeux et logiciels à la souris.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (831).png" alt=""><figcaption></figcaption></figure></div>

### Raccourcis

Le core bluemsx utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

openMSX :

| Action                            | Manette         | Clavier         |
| --------------------------------- | --------------- | --------------- |
| Quitter                           | HOTKEY + START  | `ALT` + `Échap` |
| Pause                             | HOTKEY + SUD    | `ALT` + `P`     |
| Sauvegarde instantanée            | HOTKEY + OUEST  | `ALT` + `F2`    |
| Chargement                        | HOTKEY + NORD   | `ALT` + `F3`    |
| Retour arrière (2 secondes)       | HOTKEY + Gauche | —               |
| Avance rapide (activer / arrêter) | HOTKEY + Droite | —               |
| Plein écran                       | —               | `ALT` + `F`     |

Les touches F1 à F5 restent celles du clavier MSX, utilisées par les jeux : c'est pour cela que les raccourcis clavier d'openMSX passent par `ALT`. L'emplacement de sauvegarde est celui choisi dans le menu des sauvegardes d'EmulationStation.

## Dossiers

| Contenu                                                                               | Dossier                                                                                                  |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| cores libretro : sauvegardes de jeu                                                   | `saves\msx1`                                                                                             |
| cores libretro : sauvegardes instantanées                                             | <p><code>saves\msx1\libretro.&#x3C;core></code></p><p>(ex. <code>saves\msx1\libretro.bluemsx</code>)</p> |
| openMSX : sauvegardes instantanées                                                    | `saves\msx1\openmsx`                                                                                     |
| openMSX : sauvegardes de jeu (SRAM)                                                   | `bios\openmsx\persistent`                                                                                |
| bluemsx : fichiers système                                                            | <p><code>bios\Machines</code></p><p><code>bios\Databases</code></p>                                      |
| openMSX : BIOS                                                                        | `bios\openmsx\share\systemroms`                                                                          |
| fbneo : BIOS                                                                          | `bios\fbneo`                                                                                             |
| openMSX : scripts de manette personnels (**UTILISER LE SCRIPT JOYSTICK UTILISATEUR**) | `emulators\openmsx\share\scripts` (`userjoystick1.tcl` à `userjoystick3.tcl`)                            |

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

Par défaut, bluemsx émule une machine **MSX** et openMSX une **Philips VG-8020**.

* bluemsx : **ÉMULATION > FORCER LE TYPE DE MSX** change de génération, par exemple pour un jeu d'une autre génération mal rangé.
* openMSX : **ÉMULATION > MACHINE** choisit une autre vraie machine (ajoutez ses BIOS). Pour une disquette, RetroBat prend la Panasonic FS-A1GT si la machine choisie n'a pas de lecteur ; pour un laserdisc, la Pioneer PX-7.

### Jeux au format FBNeo

Le core fbneo ne lit que les jeux en cartouche de son set MSX (archives `.zip` nommées comme dans FBNeo). Ajoutez le BIOS `msx.zip` (voir [**BIOS**](msx.md#bios)). Les autres jeux se lancent avec bluemsx ou openMSX.

### Laserdisc

Les jeux laserdisc du Pioneer PX-7 (fichier vidéo `.ogv`) se lancent avec openMSX, qui prend la machine Pioneer PX-7 : ajoutez ses BIOS (voir [**BIOS**](msx.md#bios)).

## Problèmes connus

<table><thead><tr><th width="314">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>openMSX affiche un fichier BIOS manquant</td><td>Ajoutez le fichier indiqué dans <code>bios\openmsx\share\systemroms</code> (voir <a href="msx.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>Une cartouche ne démarre pas avec bluemsx</td><td>Essayez openMSX, ou choisissez le type de cartouche avec <strong>ÉMULATION > MAPPER DE CARTOUCHE</strong>.</td></tr><tr><td>Le jeu ne réagit pas à la manette</td><td>Le jeu se joue au clavier : utilisez le clavier du PC ou <strong>RETROPAD EN CLAVIER</strong> (voir <a href="msx.md#controles"><strong>Contrôles</strong></a>).</td></tr><tr><td>Un <code>.m3u</code>, un <code>.wav</code> ou un <code>.ogv</code> ne se lance pas</td><td><code>.m3u</code> : bluemsx seulement ; <code>.wav</code> et <code>.ogv</code> : openMSX seulement.</td></tr><tr><td>Un jeu ne démarre pas avec fbneo</td><td>Le jeu doit être au format FBNeo, avec <code>msx.zip</code> (voir <a href="msx.md#jeux-au-format-fbneo"><strong>Jeux au format FBNeo</strong></a>).</td></tr></tbody></table>
