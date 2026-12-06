---
description: Amstrad
---

# Amstrad PCW

<div align="left"><figure><img src="../../../.gitbook/assets/image (878).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

L'**Amstrad PCW** (Personal Computer Word-processor) est une gamme d'ordinateurs lancée au Royaume-Uni en septembre 1985 par Amstrad, la société d'Alan Sugar. Comme pour le CPC, tout est dans la boîte : l'unité centrale intégrée à l'écran monochrome vert, le clavier, le lecteur de disquettes 3 pouces, et même une imprimante. La machine démarre sur **LocoScript**, son traitement de texte, et fait aussi tourner le système **CP/M Plus**.

Le PCW repose sur un processeur Z80 à 4 MHz, avec 256 Ko de mémoire pour le **PCW 8256** et 512 Ko et un second lecteur pour le **PCW 8512**. Son écran affiche 720 × 256 points en monochrome. Malgré le même processeur, il n'est pas compatible avec le CPC. D'autres modèles ont suivi jusqu'en 1995 (PCW 9512, PcW 9256, PcW 10, PcW 16).

Vendu à prix cassé face aux PC de l'époque, le PCW a été un grand succès dans les bureaux et chez les particuliers britanniques. Ce n'était pas une machine de jeu, mais il a eu ses jeux, comme Batman ou Head Over Heels, et de nombreux jeux d'aventure.

{% embed url="https://fr.wikipedia.org/wiki/Amstrad_PCW" %}

## En bref

<table><thead><tr><th width="285.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\pcw</code></td></tr><tr><td><strong>Extensions</strong></td><td>.dsk .m3u .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: zesarpcw</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (touches du jeu placées sur la manette par le core)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: zesarpcw</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

Un seul émulateur est disponible : le core **libretro: zesarpcw** (ZEsarPCW, tiré de l'émulateur ZEsarUX). Il émule le PCW 8256 et le PCW 8512, avec un clavier virtuel, les touches des jeux déjà placées sur la manette, les sauvegardes instantanées, le rembobinage et les jeux sur plusieurs disquettes.

Il n'a ni jeu en réseau, ni RetroAchievements, ni run-ahead.

## BIOS

Aucun BIOS n'est nécessaire : le core démarre les disquettes avec son propre programme de démarrage, sans ROM ni disquette système d'Amstrad.

Par défaut, RetroBat émule un **PCW 8512** (512 Ko). L'option **ÉMULATION > MODÈLE DE MACHINE ÉMULÉE** permet de choisir le **PCW 8256** (256 Ko).

## Quel format de jeu ?

<table><thead><tr><th width="221.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dsk</strong></td><td>Image d'une disquette. La plupart des jeux démarrent tout seuls.</td></tr><tr><td><strong>.m3u</strong></td><td>Jeu sur plusieurs disquettes (voir Guides).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Archive contenant un <code>.dsk</code>, extraite au lancement.</td></tr></tbody></table>

Certains programmes ne démarrent pas seuls : ce sont des programmes CP/M. Pour ceux que le core connaît, l'option **ÉMULATION > LANCEMENT AUTOMATIQUE DE CP/M** (activée par défaut) démarre CP/M puis lance le programme, comme on le ferait à la main sur la vraie machine.

## Contrôles

### Manette

RetroBat configure automatiquement la manette. Le PCW n'a pas de joystick : les jeux se jouent au clavier. Le core place donc sur la manette les touches dont chaque jeu a besoin. Il reconnaît environ 140 jeux d'après leur disquette (ou d'après leur nom dans la liste de MAME, par exemple `batman.dsk`).

Pour un jeu qu'il ne connaît pas, le core utilise cette disposition :

<table><thead><tr><th width="269">Manette RetroBat</th><th>PCW</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Flèches</td></tr><tr><td>SUD</td><td>ESPACE</td></tr><tr><td>EST</td><td>RETURN</td></tr><tr><td>START</td><td>RETURN</td></tr><tr><td>R3</td><td>EXIT (retour à l'écran titre)</td></tr><tr><td>L3</td><td>Clavier virtuel</td></tr></tbody></table>

Une seule manette est utilisée.

### Clavier virtuel

**L3** affiche ou masque le clavier virtuel. Le bouton choisi est réservé au clavier virtuel : il n'envoie plus rien au jeu.

<table><thead><tr><th width="257.75">Manette RetroBat</th><th>Clavier virtuel</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Se déplacer</td></tr><tr><td>L1 / R1</td><td>Se déplacer de trois touches</td></tr><tr><td>EST</td><td>Appuyer sur la touche choisie</td></tr><tr><td>OUEST</td><td>DEL (effacer)</td></tr><tr><td>NORD</td><td>RETURN</td></tr></tbody></table>

L'option **CONTRÔLES > BOUTON CLAVIER VIRTUEL** permet de choisir un autre bouton. Évitez **SELECT** : c'est le bouton HOTKEY de RetroBat.

### Clavier

Un clavier branché sur le PC sert de clavier PCW. Activez **CONTRÔLES > FOCUS CLAVIER** pour que les touches ne déclenchent pas les raccourcis de RetroArch (F1 ouvre sinon le menu de RetroArch). La touche **Arrêt défil** active ou désactive ce mode en jeu.

<table><thead><tr><th width="260.25">Clavier du PC</th><th>PCW</th></tr></thead><tbody><tr><td>Échap</td><td>STOP</td></tr><tr><td>Ctrl droit</td><td>EXIT</td></tr><tr><td>Ctrl gauche</td><td>EXTRA</td></tr><tr><td>Alt gauche</td><td>ALT</td></tr><tr><td>Alt droit</td><td>PTR</td></tr><tr><td>F1, F3, F5, F7</td><td>f1/f2, f3/f4, f5/f6, f7/f8</td></tr><tr><td>Retour arrière / Suppr</td><td>DEL (gauche / droite)</td></tr></tbody></table>

Les touches CUT, COPY, PASTE et CAN n'ont pas de touche sur le PC : utilisez le clavier virtuel, ou assignez-les dans le menu de RetroArch (options du core) avec **CONTRÔLES > ASSIGNATION DU CLAVIER PHYSIQUE** sur **PERSONNALISÉ**.

### Raccourcis

Le core utilise les raccourcis de RetroArch. Pour plus de détails, voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="270.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes instantanées</td><td><code>saves\pcw\libretro.zesarpcw</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

Le core n'écrit jamais dans vos fichiers `.dsk`.

## Guides

### Jeux sur plusieurs disquettes

Créez un fichier `.m3u` qui liste les disquettes du jeu, une par ligne, dans l'ordre :

```
Mon jeu (Disk 1).dsk
Mon jeu (Disk 2).dsk
```

Rangez les `.dsk` à côté du `.m3u` (ou dans un sous-dossier, en écrivant le chemin dans le `.m3u`). En jeu, changez de disquette dans le menu de RetroArch : **Contrôle des disques** (éjecter, choisir la disquette, insérer).

### Autres options utiles

| Option                                                    | Effet                                                                                                                                                                                                                           |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VIDÉO > MODE COULEUR**                                  | Monochrome (720 × 256, par défaut), 4 couleurs ou 16 couleurs, pour les programmes qui gèrent la couleur. Pour garder le mode choisi, désactivez **VIDÉO > CHANGEMENT DE MODE VIDÉO**, qui laisse le programme changer de mode. |
| **VIDÉO > PALETTE CGA**                                   | Couleurs du mode 4 couleurs.                                                                                                                                                                                                    |
| **VIDÉO > RECADRER SUR LA ZONE DE JEU**                   | Retire la bordure vide autour du jeu. **INTELLIGENT** garde l'image entière quand le jeu l'utilise.                                                                                                                             |
| **RENDU VISUEL > TYPE DE MONITEUR**                       | Couleur de l'écran monochrome : vert (par défaut), blanc ou ambre.                                                                                                                                                              |
| **AUDIO > PUCE SONORE AY**                                | Extension sonore dk'tronics, utilisée par beaucoup de jeux pour la musique. Activée par défaut.                                                                                                                                 |
| **AUDIO > HAUT-PARLEUR INTERNE**                          | Bip du PCW. Activé par défaut.                                                                                                                                                                                                  |
| **AUDIO > BRUITS DES LECTEURS DE DISQUETTES**             | Bruits du lecteur pendant les chargements.                                                                                                                                                                                      |
| **AUDIO > TAUX D'ÉCHANTILLONNAGE**                        | 15 600 Hz (fréquence d'origine, par défaut) ou 48 000 Hz.                                                                                                                                                                       |
| **CONTRÔLES > DISPOSITION DU CLAVIER VIRTUEL**            | Libellés des touches : UK (par défaut) ou US.                                                                                                                                                                                   |
| **CONTRÔLES > AFFICHAGE DU CLAVIER VIRTUEL**              | Panneau opaque, touches seules ou transparent.                                                                                                                                                                                  |
| **CONTRÔLES > DURÉE MINIMALE D'APPUI DU CLAVIER VIRTUEL** | Durée d'appui d'une touche après un appui court (60 ms par défaut). À augmenter si un jeu ne voit pas les touches.                                                                                                              |

## Problèmes connus

<table><thead><tr><th width="319">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Une partie sauvegardée dans le jeu est perdue au lancement suivant</td><td>Le core n'écrit pas sur les disquettes : les sauvegardes faites dans le jeu ne sont gardées que dans les sauvegardes instantanées. Faites une sauvegarde instantanée avant de quitter.</td></tr><tr><td>Une sauvegarde instantanée ne se charge pas</td><td>Elle a été faite avec l'autre modèle de PCW. Remettez le même modèle dans <strong>MODÈLE DE MACHINE ÉMULÉE</strong>.</td></tr><tr><td>Un programme CP/M ne démarre pas</td><td>Vérifiez que <strong>LANCEMENT AUTOMATIQUE DE CP/M</strong> est activé. Le lancement automatique ne marche que pour les programmes connus du core.</td></tr><tr><td>La manette ne fait rien dans un jeu</td><td>Le jeu n'est pas reconnu et la disposition par défaut ne lui convient pas : jouez au clavier (avec <strong>FOCUS CLAVIER</strong>) ou avec le clavier virtuel (L3).</td></tr><tr><td>Le mode couleur choisi revient en monochrome</td><td>Le programme change lui-même de mode : désactivez <strong>VIDÉO > CHANGEMENT DE MODE VIDÉO</strong>.</td></tr></tbody></table>
