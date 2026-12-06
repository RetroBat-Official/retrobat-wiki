---
description: Apple
---

# Apple II

<div align="left"><figure><img src="../../../../.gitbook/assets/image (615).png" alt="" width="424"><figcaption></figcaption></figure></div>

## Présentation

L'**Apple II** est l'un des premiers micro-ordinateurs personnels vendus en grand nombre. Conçu par Steve Wozniak, il sort en 1977, suivi de l'Apple II Plus (1979), de l'Apple //e (1983, puis sa version « Enhanced » en 1985) et des portables //c et //c Plus. Sa production s'arrête en 1993. Ses programmes tiennent sur des disquettes 5,25 pouces, lues par le lecteur Disk II.

Sa ludothèque est immense : **Lode Runner**, **Karateka**, **Prince of Persia**, **Ultima**, **Wizardry**, **Choplifter**, **The Oregon Trail**, **Castle Wolfenstein**, **Conan**, ainsi que de nombreuses démos européennes récentes.

RetroBat propose huit émulateurs : **AppleWin** (par défaut), **POM2**, **Mednafen**, **BizHawk**, les cores libretro **applewin**, **pom2** et **mame**, et **MAME**.

{% embed url="https://fr.wikipedia.org/wiki/Apple_II" %}

## En bref

<table><thead><tr><th width="255.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\apple2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.nib .do .po .dsk .woz .d13 .2mg .m3u .hdv .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>applewin</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun pour AppleWin et le core applewin ; ROM POM2 dans <code>bios\pom2</code> (POM2 et core pom2)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique : Mednafen, cores applewin et pom2 ; AppleWin utilise la manette Windows ; POM2, BizHawk, MAME : PadToKey</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Cores libretro (pom2 avec rembobinage), BizHawk (gérées par RetroBat)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>BizHawk, core pom2</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Cores libretro mame et pom2</td></tr><tr><td><strong>BIOS optionnels</strong></td><td>PROM Disk II et ROM de la carte souris POM2 dans <code>bios\pom2</code>, ROM Mednafen et BizHawk, archives MAME dans <code>bios</code></td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="163.25">Émulateur</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>applewin</strong> (défaut)</td><td>La référence sous Windows : très compatible, ROM intégrées, nombreux types d'écran.</td><td>Ne lit pas les <code>.zip</code> ni les <code>.d13</code>. Sauvegardes instantanées non gérées par RetroBat. Réglages enregistrés dans le registre Windows.</td></tr><tr><td><strong>pom2</strong></td><td>Émulateur récent : //e, //c, //c Plus et modèles PAL (50 Hz) pour les démos européennes, filtres CRT, turbo disque, souris en paddles, disque suivant dans le lecteur 2, menu disques.</td><td>Demande les ROM dans <code>bios\pom2</code>. Pas de sauvegardes instantanées.</td></tr><tr><td><strong>mednafen</strong></td><td>Apple II, II+ et //e, manette configurée automatiquement.</td><td>Demande ses ROM dans <code>bios</code>. Ne lit pas les <code>.zip</code>, <code>.nib</code>, <code>.hdv</code> ni <code>.2mg</code>.</td></tr><tr><td><strong>bizhawk</strong></td><td>Sauvegardes instantanées gérées par RetroBat, RetroAchievements.</td><td>Demande <code>AppleIIe.rom</code> et <code>AppleIIe_DiskII.rom</code>. Clavier seulement. Ne lit que les <code>.dsk</code>, <code>.do</code> et <code>.po</code>.</td></tr><tr><td><strong>libretro: applewin</strong></td><td>AppleWin dans RetroArch : sauvegardes instantanées, shaders, changement de disque, cartes d'extension.</td><td>Ne lit pas les <code>.d13</code>.</td></tr><tr><td><strong>libretro: pom2</strong></td><td>POM2 dans RetroArch : sauvegardes instantanées, rembobinage, run-ahead, jeu en réseau (jeux au clavier compris), RetroAchievements, changement de disque, lit les <code>.zip</code>.</td><td>Demande les ROM dans <code>bios\pom2</code>.</td></tr><tr><td><strong>libretro: mame</strong>, <strong>mame</strong></td><td>Listes logicielles MAME, nombreuses cartes d'extension.</td><td>Demandent les archives MAME. Pas de configuration automatique de la manette.</td></tr></tbody></table>

## BIOS

**AppleWin** et le **core applewin** ont leurs ROM intégrées : rien à installer. Les autres émulateurs ont besoin de leurs propres fichiers, tous dans `bios` :

<table><thead><tr><th width="177">Émulateur</th><th width="441.25">Fichiers</th><th>Dossier</th></tr></thead><tbody><tr><td>POM2, core pom2</td><td>ROM de la machine choisie et de son générateur de caractères (voir ci-dessous)</td><td><code>bios\pom2</code></td></tr><tr><td>Mednafen</td><td><code>apple2-asoft-auto.rom</code>, <code>apple2-int-auto.rom</code>, <code>disk2-13boot.rom</code>, <code>disk2-13seq.rom</code>, <code>disk2-16boot.rom</code>, <code>disk2-16seq.rom</code></td><td><code>bios</code></td></tr><tr><td>BizHawk</td><td><code>AppleIIe.rom</code>, <code>AppleIIe_DiskII.rom</code></td><td><code>bios</code></td></tr><tr><td>MAME, core mame</td><td><code>apple2ee.zip</code> et <code>apple2e.zip</code> (Apple //e Enhanced, modèle par défaut), <code>apple2.zip</code>, <code>apple2p.zip</code>, <code>a2diskiing.zip</code>, <code>d2fdc.zip</code>, <code>votrsc01a.zip</code> ; <code>a2cffa2.zip</code> pour les disques durs <code>.hdv</code></td><td><code>bios</code></td></tr></tbody></table>

Les listes logicielles MAME (`apple2_cass.xml`, `apple2_flop_clcracked.xml`, `apple2_flop_misc.xml`, `apple2_flop_orig.xml`) vont dans `bios\mame\hash`.

#### **ROM POM2** (noms de POM2) :

| Machine                     | ROM système                                              | ROM de caractères                             |
| --------------------------- | -------------------------------------------------------- | --------------------------------------------- |
| Apple //e Enhanced (défaut) | `apple2e.rom`                                            | `apple2e_char.rom`                            |
| Apple ]\[                   | `apple2o.rom` ou `apple2.rom`                            | `apple2_char.rom`                             |
| Apple ]\[+                  | `apple2p.rom` ou `apple2.rom`                            | `apple2_char.rom`                             |
| Apple //e Unenhanced        | `apple2e_unenh.rom` ou `342-0135-b.64.rom`               | `apple2e_char_2k.rom` ou `342-0133-a.chr.rom` |
| Apple //c                   | `apple2c-32Kv0.rom`, `apple2c-16K.rom` ou `3420033a.256` | `apple2e_char.rom`                            |
| Apple //c Plus              | `apple2cp.rom` ou `apple2c-plus.rom`                     | `apple2e_char.rom`                            |

POM2 a ses propres PROM Disk II (16 et 13 secteurs). Les PROM d'Apple sont optionnelles, et utilisées à la place si elles sont présentes : `disk2.rom` et `diskii_p6.rom` (16 secteurs), `disk2_13.rom` et `diskii_p6_13.rom` (13 secteurs, DOS 3.1 / 3.2).

La carte souris demande `mouse_341-0270-c.bin` (option **CARTE SOURIS APPLE** du core pom2) ; `mouse_341-0269.bin` est optionnelle.

* **POM2** : RetroBat copie les ROM de `bios\pom2` dans le dossier de POM2, et affiche le nom du fichier manquant si la ROM de la machine ou de caractères n'est pas trouvée.
* **Core pom2** : il lit `bios\pom2` directement. En machine **AUTOMATIQUE**, il prend la machine demandée par un disque WOZ, sinon la première dont les ROM sont présentes (//e Enhanced, //e, //c, ]\[+). Les bruits des lecteurs viennent du dossier `floppy_samples` (livré avec le core), à placer dans `bios\pom2`.

## Quel format de jeu ?

<table><thead><tr><th width="159">Format</th><th>Remarques</th></tr></thead><tbody><tr><td><strong>.woz</strong></td><td>Copie fidèle de la disquette, protections comprises. Le format le plus sûr pour les jeux protégés.</td></tr><tr><td><strong>.dsk</strong>, <strong>.do</strong>, <strong>.po</strong></td><td>Images de disquettes 5,25 pouces (ordre DOS 3.3 ou ProDOS).</td></tr><tr><td><strong>.nib</strong></td><td>Image « nibble » de disquette 5,25 pouces.</td></tr><tr><td><strong>.d13</strong></td><td>Disquette 13 secteurs (DOS 3.1 / 3.2) : POM2, Mednafen, MAME.</td></tr><tr><td><strong>.2mg</strong></td><td>Disquette 5,25 ou 3,5 pouces, ou disque dur, selon sa taille : POM2, AppleWin, core applewin, MAME.</td></tr><tr><td><strong>.hdv</strong></td><td>Image de disque dur ProDOS.</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disques d'un jeu sur plusieurs disquettes.</td></tr><tr><td><strong>.zip</strong></td><td>POM2 (standalone et core) et MAME. Un zip de plusieurs disques contient les disques du jeu, pris dans l'ordre de leurs noms (ou dans l'ordre de son propre <code>.m3u</code>).</td></tr></tbody></table>

Un émulateur qui ne lit pas un format n'est pas proposé pour les jeux dans ce format.

## Contrôles

### Configuration par émulateur

L'Apple II se pilote surtout au clavier. Pour jouer à la manette avec un émulateur sans configuration automatique, créez un profil **PadToKey** (voir la page [**PadToKey**](../../../../controleurs/pad2key.md)). Le port jeu de l'Apple II reçoit un joystick analogique à deux boutons, ou deux paddles.

* **AppleWin** : la première manette Windows sert de joystick (sinon les flèches du clavier). **CONTRÔLES > TYPE DE JOYSTICK JOUEUR 1** / **JOUEUR 2** : joystick, clavier (flèches ou pavé numérique) ou souris.
* **Core applewin** : **CONTRÔLES > PÉRIPHÉRIQUE JOUEUR 1** : manette avec la croix (par défaut), manette avec le stick analogique (mouvement progressif, pour les paddles), ou souris comme paddles. **TYPE DE CLAVIER** : ASCII (par défaut) ou clavier d'origine de la machine. **FOCUS CLAVIER** donne tout le clavier au jeu (Arrêt défil pour basculer).
* **Core pom2** : manette configurée automatiquement, voir ci-dessous.
* **Mednafen** : manette configurée automatiquement, SUD / EST = boutons 1 / 2, L1 = choix de la résistance des paddles. **CONTRÔLES > TYPE DE CONTRÔLEUR** : joystick (stick analogique), manette (croix) ou joystick Atari.
* **POM2** : **CONTRÔLES > MANETTE DU PORT JEU** choisit la manette (automatique par défaut). **LA SOURIS PILOTE LES PADDLES** pour Arkanoid, Breakout et les jeux à paddles, **COURSE DU PADDLE SOURIS**, **ZONE MORTE DU STICK**. **START** (ou **F1**) ouvre le menu disques.
* **BizHawk** : clavier de l'Apple //e uniquement.
* **MAME, core mame** : **CONTRÔLES > TYPE DE JOYSTICK** (Apple, Sirius / Atari pour l'Apple II Plus, Gizmo).

### Core pom2

<table><thead><tr><th width="242.75">Apple II</th><th>Manette</th></tr></thead><tbody><tr><td>Joystick</td><td>Stick gauche ou croix</td></tr><tr><td>Bouton 0 / bouton 1</td><td>SUD / EST</td></tr><tr><td>Entrée / Échap</td><td>START / SELECT</td></tr><tr><td>Clavier virtuel</td><td>L3</td></tr><tr><td>Disque suivant</td><td>R3</td></tr></tbody></table>

La seconde manette sert de second joystick (paddles 2 et 3).

* **CONTRÔLES > PÉRIPHÉRIQUE JOUEUR 1** : joystick Apple II (par défaut), ou clavier (flèches, I J K M ou W A S D, avec Espace et Entrée) pour les jeux qui se jouent au clavier.
* **CONTRÔLES > PROFILS DE MANETTE PAR JEU** (activé par défaut, avec le joystick Apple II) : 39 jeux connus reçoivent leurs touches sur la manette, d'après leur manuel. Les jeux au joystick gardent le stick et les boutons.
* **CONTRÔLES > ZONE MORTE DU STICK** ; **FOCUS CLAVIER** donne tout le clavier au jeu (Arrêt défil pour basculer).

### Raccourcis

#### Cores libretro, Mednafen, BizHawk, MAME

Raccourcis par défaut de RetroBat (sauvegarde, chargement, capture…). Pour plus de détails, voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

#### **AppleWin, POM2**

| Raccourci          | Action  |
| ------------------ | ------- |
| **HOTKEY + START** | Quitter |

AppleWin garde ses propres touches au clavier : `F11` / `F12` sauvegardent et chargent un instantané (non géré par RetroBat).

## Écriture sur les disquettes

Beaucoup de jeux Apple II enregistrent la partie directement sur leur disquette. RetroBat ne modifie jamais les fichiers de `roms\apple2`. L'option **ÉMULATION > AUTORISER LES JEUX À ÉCRIRE SUR LES IMAGES DISQUE** (AppleWin, cores applewin et pom2, POM2, Mednafen, BizHawk) décide de ce qui se passe :

<table><thead><tr><th width="326.5">Choix</th><th>Effet</th></tr></thead><tbody><tr><td><strong>NON (LECTURE SEULE)</strong> (défaut)</td><td>La disquette est protégée en écriture : le jeu ne peut pas enregistrer.</td></tr><tr><td><strong>OUI (COPIE DE TRAVAIL DANS SAVES)</strong></td><td>Le jeu tourne sur une copie de la disquette, créée au premier lancement dans <code>saves\apple2\&#x3C;émulateur></code> puis réutilisée : la progression est gardée d'une partie à l'autre.</td></tr><tr><td><strong>OUI ET RÉINITIALISER LE DISQUE</strong></td><td>Repart de la disquette d'origine (l'ancienne copie est gardée en <code>.bak</code>).</td></tr></tbody></table>

Mednafen et BizHawk gardent les modifications dans leurs propres fichiers au lieu d'une copie de la disquette : la réinitialisation les met de côté de la même façon.

Le core pom2 fait ses propres copies, dans `saves\apple2\pom2\disks\<jeu>\` (`<jeu>` = nom du `.m3u`, du disque ou du zip, sans extension). Un nom avec des accents ou des caractères spéciaux est simplifié et suivi d'un code entre crochets ; un fichier `.source` accompagne chaque copie. Avec **NON**, tous les disques sont protégés en écriture ; **OUI ET RÉINITIALISER LE DISQUE** met de côté le dossier du jeu en `.bak`.

## Dossiers

| Contenu                                               | Dossier                                                  |
| ----------------------------------------------------- | -------------------------------------------------------- |
| ROM (POM2, core pom2) et `floppy_samples` (core pom2) | `bios\pom2`                                              |
| ROM (Mednafen, BizHawk, MAME)                         | `bios`                                                   |
| AppleWin : copies de travail des disquettes           | `saves\apple2\applewin`                                  |
| AppleWin : configuration                              | Registre Windows (`HKEY_CURRENT_USER\SOFTWARE\AppleWin`) |
| Core applewin : copies de travail des disquettes      | `saves\apple2`                                           |
| Core applewin : sauvegardes instantanées              | `saves\apple2\libretro.applewin`                         |
| Core pom2 : copies des disquettes                     | `saves\apple2\pom2\disks\<jeu>`                          |
| Core pom2 : zip extraits                              | `saves\apple2\pom2\archives`                             |
| Core pom2 : sauvegardes instantanées                  | `saves\apple2\libretro.pom2`                             |
| POM2 : copies de travail des disquettes               | `saves\apple2\pom2`                                      |
| POM2 : configuration                                  | `emulators\pom2\POM2\state.cfg`                          |
| Mednafen : modifications des disquettes               | `saves\apple2` (`<jeu>.<n>.afd.gz`, `<jeu>.0.ahd.gz`)    |
| BizHawk : modifications des disquettes                | `saves\apple2\bizhawk` (`<jeu>.SaveRAM`)                 |
| BizHawk : sauvegardes instantanées                    | `saves\apple2\bizhawk\sstates\AppleII`                   |
| Listes logicielles MAME                               | `bios\mame\hash`                                         |

## Guides

### Jeux sur plusieurs disquettes

Créez un fichier `.m3u` dans `roms\apple2`, avec une ligne par disquette, dans l'ordre :

```
Ultima IV (Disk 1).woz
Ultima IV (Disk 2).woz
```

Avec POM2 et le core pom2, un zip de plusieurs disques marche comme un `.m3u`.

* **AppleWin** et **MAME** chargent les deux premières disquettes dans les lecteurs 1 et 2.
* **Core applewin** : changement de disque avec les raccourcis RetroArch ; **ÉMULATION > UTILISER LES DEUX LECTEURS DE DISQUETTES** charge les deux premières dans les lecteurs 1 et 2, **DISQUE DE DÉMARRAGE M3U** repart du dernier disque utilisé.
* **POM2** : **ÉMULATION > NUMÉRO DE DISQUE (M3U)** choisit le disque de démarrage ; **UTILISER LES DEUX LECTEURS DE DISQUETTES** (activé par défaut) met le disque suivant dans le lecteur 2 ; les autres disques se changent dans le menu disques (**START** ou **F1**).
* **Core pom2** : changement de disque avec les raccourcis RetroArch ou **R3** ; **ÉMULATION > UTILISER LES DEUX LECTEURS DE DISQUETTES** (activé par défaut) met le disque suivant dans le lecteur 2 ; **LECTEUR CIBLE DU CHANGEMENT DE DISQUE** choisit le lecteur où le disque change.

### Démos européennes (50 Hz)

Certaines démos et quelques programmes européens ont été écrits pour un Apple //e PAL :

* **POM2** : choisissez un modèle PAL dans **ÉMULATION > MACHINE ÉMULÉE** ;
* **cores applewin et pom2** : **ÉMULATION > FRÉQUENCE DE RAFRAÎCHISSEMENT VIDÉO** sur 50 Hz. Avec le core pom2, **AUTOMATIQUE** choisit 50 Hz pour la démo DIX.

### Disques durs (.hdv, .2mg)

* AppleWin et le core applewin lisent les `.hdv` grâce au contrôleur de disque dur du slot 7 (activé par défaut).
* POM2 et le core pom2 lisent les `.hdv` et les `.2mg` / `.po` de grande taille sans réglage.
* Avec MAME et le core mame, ajoutez `a2cffa2.zip` dans `bios` et choisissez **ÉMULATION > FORCER LE TYPE DE MÉDIA > Image de disque dur** : RetroBat installe alors la carte CFFA 2.0 dans le slot 7.

### Jeu en réseau (core pom2)

Les deux joueurs doivent avoir les mêmes jeux et les mêmes options. Pour les jeux au clavier, RetroBat passe le clavier en mode jeu en réseau (disposition QWERTY pendant la partie). La souris (carte AppleMouse) passe aussi par le jeu en réseau.

⚠ Le joueur qui rejoint reçoit les disques de l'hôte dans ses propres copies (`saves\apple2\pom2\disks\<jeu>`). Pour garder sa progression, copiez ce dossier ailleurs avant de rejoindre une partie.

### Autres options utiles

| Option                                                                                                                | Effet                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **ÉMULATION > MACHINE ÉMULÉE**                                                                                        | Modèle d'Apple II (AppleWin, cores applewin et pom2, POM2).                                                    |
| **ÉMULATION > MÉMOIRE AUXILIAIRE (RAMWORKS)**                                                                         | Carte mémoire des //e, pour les quelques programmes qui demandent plus de 64 Ko (POM2, core pom2).             |
| **RENDU VISUEL > TYPE D'ÉCRAN**                                                                                       | Couleur RGB, composite (couleurs baveuses d'époque), télévision ou moniteur monochrome vert / ambre / blanc.   |
| **RENDU VISUEL > SCANLINES** (core applewin), **EFFETS CRT** (POM2)                                                   | Aspect d'un écran cathodique.                                                                                  |
| **SLOTS D'EXTENSION > SLOT 4** (core applewin), **CARTE SON DU SLOT 4** (POM2), **CARTE SON** (core pom2)             | Carte son Mockingboard (par défaut), Phasor, carte souris…                                                     |
| **SLOTS D'EXTENSION > CARTE SOURIS APPLE** (core pom2)                                                                | Carte AppleMouse du slot 4, pour Apple II DeskTop et les programmes à la souris (le //c a sa souris intégrée). |
| **ÉMULATION > TURBO DISQUE** (POM2, core pom2)                                                                        | Chargements beaucoup plus rapides.                                                                             |
| **ÉMULATION > ROM DE CARACTÈRES** (POM2)                                                                              | Jeu de caractères français, britannique, allemand…                                                             |
| **AUDIO > BRUITS DES LECTEURS DE DISQUETTES** (core pom2), **DÉSACTIVER LES BRUITS DES LECTEURS DE DISQUETTE** (POM2) | Bruits mécaniques des lecteurs.                                                                                |

## Problèmes connus

| Problème                                                       | Solution                                                                                                |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Le jeu affiche une erreur d'écriture ou ne garde pas la partie | Activez **ÉMULATION > AUTORISER LES JEUX À ÉCRIRE SUR LES IMAGES DISQUE**.                              |
| Un `.zip` ne se lance pas avec AppleWin, Mednafen ou BizHawk   | Ces émulateurs ne lisent pas les archives : décompressez le jeu, ou utilisez POM2 (standalone ou core). |
| POM2 indique « Missing POM2 ROM »                              | Ajoutez dans `bios\pom2` la ROM de la machine ou de caractères indiquée.                                |
| Core pom2 : pas de bruits de lecteurs                          | Copiez le dossier `floppy_samples` dans `bios\pom2`.                                                    |
| Un jeu protégé ne démarre pas                                  | Utilisez la version `.woz` du jeu.                                                                      |
| Le jeu ne réagit pas à la manette                              | Créez un profil PadToKey, ou vérifiez le type de joystick de l'émulateur.                               |
