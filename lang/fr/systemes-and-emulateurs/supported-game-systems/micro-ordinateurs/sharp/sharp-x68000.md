---
description: Sharp
---

# Sharp X68000

<div align="left"><figure><img src="../../../../.gitbook/assets/image (818).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

Le **Sharp X68000** est un ordinateur japonais sorti en 1987, vendu seulement au Japon jusqu'en 1993 (X68030). Avec son processeur Motorola 68000 et ses circuits graphiques et sonores (puce FM Yamaha YM2151, son ADPCM) proches de ceux des bornes d'arcade de l'époque, il a reçu des adaptations très fidèles des jeux d'arcade : Street Fighter II, Final Fight, Gradius, Ghouls'n Ghosts… ainsi que des exclusivités comme Akumajō Dracula (Castlevania Chronicles).

{% embed url="https://fr.wikipedia.org/wiki/Sharp_X68000" %}

## En bref

<table><thead><tr><th width="287.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\x68000</code></td></tr><tr><td><strong>Extensions</strong></td><td>.dim .img .d88 .88d .hdm .dup .2hd .xdf .hdf .cmd .m3u .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: px68k</td></tr><tr><td><strong>BIOS</strong></td><td><code>iplrom.dat</code> et <code>cgrom.dat</code> obligatoires</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>core libretro</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>core libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="149">Émulateur</th><th width="135.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: px68k</strong> (défaut)</td><td>Tout le monde</td><td>Sauvegardes instantanées, retour arrière, jeu en réseau, manettes 8 boutons (Mega Drive, Super Famicom).</td><td>—</td></tr><tr><td><strong>xm6pro</strong></td><td>Puristes</td><td>XM6 Pro-68k : émulation plus précise, carte MIDI, disques durs, <code>.zip</code> lus directement.</td><td>Pas de sauvegardes instantanées gérées par RetroBat, pas de <code>.cmd</code>.</td></tr></tbody></table>

**En cas de doute, gardez libretro: px68k.**

## BIOS

<table><thead><tr><th width="130.25">Fichier</th><th width="184">Description</th><th width="123.5">Dossier</th><th>md5</th></tr></thead><tbody><tr><td><code>iplrom.dat</code></td><td>ROM de démarrage (IPL)</td><td><code>bios\keropi</code></td><td>7fd4caabac1d9169e289f0f7bbf71d8e</td></tr><tr><td><code>cgrom.dat</code></td><td>Police de caractères</td><td><code>bios\keropi</code></td><td>cb0a5cfcf7247a7eab74bb2716260269</td></tr></tbody></table>

Ces deux fichiers sont obligatoires et contrôlés par RetroBat. Pour XM6, RetroBat copie `iplrom.dat` dans `emulators\xm6pro` (`cgrom.dat` y est déjà fourni).

## Quel format de jeu ?

<table><thead><tr><th width="301.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dim</strong>, <strong>.xdf</strong>, <strong>.2hd</strong>, <strong>.hdm</strong>, <strong>.d88</strong>, <strong>.88d</strong>, <strong>.dup</strong>, <strong>.img</strong></td><td>Image d'une disquette.</td></tr><tr><td><strong>.hdf</strong></td><td>Image d'un disque dur (SASI).</td></tr><tr><td><strong>.cmd</strong></td><td>Fichier de commande de px68k (disques à charger) ; px68k seulement.</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disquettes d'un jeu, une par ligne.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé.</td></tr></tbody></table>

## Contrôles

RetroBat configure les manettes des joueurs 1 et 2 pour les deux émulateurs. Le joystick du X68000 a deux boutons :

<table><thead><tr><th width="241.5">Manette RetroBat</th><th>X68000</th></tr></thead><tbody><tr><td>Croix</td><td>Croix</td></tr><tr><td>SUD</td><td>Bouton A</td></tr><tr><td>EST</td><td>Bouton B</td></tr></tbody></table>

Avec le core px68k, NORD et OUEST doublent A et B, et L2 ouvre le menu de px68k. Avec XM6, les manettes sont lues en DirectInput : l'ordre ci-dessus est celui d'une manette Xbox, il peut changer sur d'autres modèles.

Le clavier du PC reste actif. Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

<table><thead><tr><th width="254.25">Option</th><th width="150.75">Émulateur</th><th>Effet</th></tr></thead><tbody><tr><td><strong>CONTRÔLES > TYPE DE CONTRÔLEUR</strong></td><td>core px68k</td><td>Manette 8 boutons <strong>Megadrive (8 boutons)</strong> ou <strong>Super Famicom (8 boutons)</strong>, pour les jeux qui la gèrent (jeux de combat Capcom).</td></tr><tr><td><strong>CONTRÔLES > MAPPING DE LA TOUCHE SELECT</strong></td><td>core px68k</td><td>Met sur SELECT une touche dont un jeu a besoin (XF1 à XF5, OPT1, OPT2, F1, F2).</td></tr><tr><td><strong>CONTRÔLES > CONTRÔLE DU CURSEUR</strong></td><td>core px68k</td><td>Pointeur des jeux à la souris piloté par la souris (défaut) ou par la manette.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (819).png" alt=""><figcaption></figcaption></figure></div>

### Raccourcis

Le core px68k utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

XM6 :

<table><thead><tr><th width="247.75">Action</th><th>Manette</th></tr></thead><tbody><tr><td>Quitter</td><td>HOTKEY + START</td></tr></tbody></table>

## Dossiers

<table><thead><tr><th width="322.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes de jeu</td><td>sur la disquette ou le disque dur du jeu (fichier dans <code>roms\x68000</code>)</td></tr><tr><td>core px68k : sauvegardes instantanées</td><td><code>saves\x68000\libretro.px68k</code></td></tr><tr><td>core px68k : BIOS et réglages</td><td><code>bios\keropi</code></td></tr><tr><td>XM6 : réglages</td><td><code>emulators\xm6pro\XM6.ini</code></td></tr></tbody></table>

## Guides

### Jeux sur plusieurs disquettes

Créez un fichier `.m3u` qui liste les disquettes du jeu, une par ligne, et lancez-le à la place des disquettes. Exemple `Mon jeu.m3u` :

```
Mon jeu (Disk 1).dim
Mon jeu (Disk 2).dim
```

* core px68k : les deux premières disquettes vont dans les lecteurs 0 et 1. Pour changer la disquette du lecteur 1 : HOTKEY + L1 (éjecter), HOTKEY + R2 / L2 (suivante / précédente), HOTKEY + L1 (insérer).
* XM6 : les deux premières disquettes vont dans les lecteurs 0 et 1, les autres sont proposées dans les fichiers récents du lecteur 1 (menu du lecteur 1).

### Disques durs

Lancez directement l'image `.hdf` : px68k la branche comme disque dur, XM6 la reconnaît aussi.

### Jeux compressés avec XM6

XM6 lit les `.zip` lui-même, mais n'y enregistre pas les sauvegardes. Les `.7z` sont décompressés par RetroBat : à la fermeture, RetroBat propose de garder les fichiers décompressés, pour conserver les sauvegardes du jeu.

## Problèmes connus

<table><thead><tr><th width="339">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Écran noir au démarrage</td><td>Ajoutez <code>iplrom.dat</code> et <code>cgrom.dat</code> dans <code>bios\keropi</code>.</td></tr><tr><td>Un jeu demande une touche introuvable sur la manette</td><td>Utilisez le clavier, <strong>MAPPING DE LA TOUCHE SELECT</strong> ou la page <a href="../../../../controleurs/pad2key.md"><strong>Clavier / PadToKey</strong></a>.</td></tr><tr><td>Un <code>.cmd</code> ne se lance pas avec XM6</td><td>Les <code>.cmd</code> sont propres à px68k.</td></tr></tbody></table>
