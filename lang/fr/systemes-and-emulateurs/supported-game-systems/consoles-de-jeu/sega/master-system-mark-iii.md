---
description: Sega
---

# Master System - Mark III



| <p></p><p><img src="../../../../.gitbook/assets/image (825).png" alt="" data-size="original"></p> | <p></p><p><img src="../../../../.gitbook/assets/image (826).png" alt="" data-size="original"></p> |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |

## Présentation

La **Mark III** est la troisième console de salon 8 bits de Sega, sortie au Japon en octobre 1985. Elle est vendue en Occident sous le nom de **Master System** (1986 en Amérique du Nord, 1987 en Europe), puis déclinée en **Master System II** (1990). Peu présente au Japon et aux États-Unis face à la NES, elle a été un grand succès en Europe et au Brésil.

Sa ludothèque compte Alex Kidd in Miracle World, Phantasy Star, Wonder Boy III: The Dragon's Trap, Sonic the Hedgehog, Castle of Illusion, Shinobi, R-Type, Golvellius… Plusieurs accessoires sont émulés par RetroBat : le pistolet **Light Phaser**, les lunettes **SegaScope 3-D**, la **puce FM** japonaise, le paddle et le Sports Pad.

La console lit aussi les jeux SG-1000 : ils se rangent dans `roms\sg1000`. Les jeux Game Gear se rangent dans `roms\gamegear`.

{% embed url="https://fr.wikipedia.org/wiki/Master_System" %}

## En bref

<table><thead><tr><th width="284"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\mastersystem</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .sms .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: genesis_plus_gx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (optionnels)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, BizHawk, jgenesis, BlastEm ; Mesen, Mednafen et ares par raccourcis ; Kega Fusion par son menu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                                | Pour qui ?               | Points forts                                                                                                         | Limites                                                            |
| ---------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **libretro: genesis\_plus\_gx** (défaut) | Tout le monde            | Très précis, Light Phaser, paddle, Sports Pad, Master Tap, Graphic Board, puce FM, RetroAchievements, jeu en réseau. | Pas de réglage des lunettes 3D.                                    |
| **libretro: picodrive**                  | Petites configurations   | Rapide, jeux coréens (mapping réglable), puce FM.                                                                    | Pas de pistolet.                                                   |
| **libretro: gearsystem**                 | Tout le monde            | Précis, Light Phaser, paddle, Sports Pad, réglage des lunettes 3D, puce FM.                                          | —                                                                  |
| **libretro: fbneo**                      | Utilisateurs de FBNeo    | Jeux au format FBNeo.                                                                                                | Les jeux doivent suivre les noms de romsets de FBNeo.              |
| **jgenesis**                             | Curieux                  | Émulateur multi-systèmes récent et précis, puce FM.                                                                  | Pas de pistolet. Pas de RetroAchievements.                         |
| **blastem**                              | Utilisateurs de BlastEm  | Émulateur Mega Drive précis, avec un mode Master System.                                                             | Pas de pistolet. Pas de RetroAchievements.                         |
| **mednafen**                             | Utilisateurs de Mednafen | Émulation solide, puce FM.                                                                                           | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis. |
| **mesen**                                | Utilisateurs de Mesen    | Mesen 2 : émulation précise, Light Phaser, puce FM, outils de débogage.                                              | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis. |
| **ares**                                 | Puristes                 | Émulation très précise.                                                                                              | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis. |
| **kega-fusion**                          | Nostalgiques             | Kega Fusion, émulateur Sega historique.                                                                              | Plus mis à jour. Seul le raccourci Quitter est configuré.          |
| **bizhawk: SMSHawk**                     | Utilisateurs de BizHawk  | Light Phaser, puce FM, RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.                         | —                                                                  |

**En cas de doute, gardez libretro: genesis\_plus\_gx.**

## BIOS

La Master System n'a pas besoin de BIOS : tous les émulateurs démarrent les jeux sans lui. Le BIOS d'origine affiche le logo Sega au démarrage.

<table><thead><tr><th width="214.5">Fichier</th><th>Description</th><th width="90.25">Dossier</th><th>md5</th></tr></thead><tbody><tr><td><code>[BIOS] Sega Master System (USA, Europe) (v1.3).sms</code></td><td>BIOS Europe / États-Unis (ares, BizHawk)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr><tr><td><code>[BIOS] Sega Master System (Japan) (v2.1).sms</code></td><td>BIOS japonais (ares, BizHawk)</td><td><code>bios</code></td><td>24a519c53f67b00640d0048ef7089105</td></tr><tr><td><code>bios_E.sms</code></td><td>BIOS Europe (genesis_plus_gx)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr><tr><td><code>bios_U.sms</code></td><td>BIOS États-Unis (genesis_plus_gx)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr><tr><td><code>bios_J.sms</code></td><td>BIOS japonais (genesis_plus_gx)</td><td><code>bios</code></td><td>24a519c53f67b00640d0048ef7089105</td></tr><tr><td><code>bios.sms</code></td><td>BIOS (gearsystem)</td><td><code>bios</code></td><td>840481177270d5642a14ca71ee72844c</td></tr></tbody></table>

Ces fichiers sont optionnels et contrôlés par RetroBat. Ce sont les mêmes BIOS sous plusieurs noms : copiez ceux de l'émulateur que vous utilisez. Pour démarrer sur le BIOS :

<table><thead><tr><th width="231.5">Émulateur</th><th>Option</th></tr></thead><tbody><tr><td>core genesis_plus_gx</td><td><strong>ÉMULATION > DÉMARRER DEPUIS LE BIOS</strong></td></tr><tr><td>core gearsystem</td><td><strong>ÉMULATION > ACTIVER LE BIOS</strong></td></tr><tr><td>BizHawk</td><td><strong>ÉMULATION > UTILISER LE BIOS SMS</strong></td></tr><tr><td>ares</td><td>Automatique quand le fichier est présent</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="179">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.sms</strong></td><td>Image d'une cartouche ou d'une carte Sega Card.</td></tr><tr><td><strong>.bin</strong></td><td>Même contenu qu'un <code>.sms</code>, sous une autre extension.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive). Avec fbneo : romset au format FBNeo.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. La manette Master System a deux boutons, **1** et **2**. Le bouton **PAUSE** se trouve sur la console : il est placé sur START.

<table><thead><tr><th width="244">Manette RetroBat</th><th>Master System</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix directionnelle</td></tr><tr><td>SUD</td><td>1</td></tr><tr><td>EST</td><td>2</td></tr><tr><td>START</td><td>PAUSE (bouton de la console)</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (827).png" alt="" width="338"><figcaption></figcaption></figure></div>

Pour placer les boutons 1 et 2 sur OUEST et SUD, activez **CONTRÔLES > TOURNER LES BOUTONS A/B/X/Y** (tous les émulateurs) :

<table><thead><tr><th width="260.25">Manette RetroBat</th><th>Master System</th></tr></thead><tbody><tr><td>OUEST</td><td>1</td></tr><tr><td>SUD</td><td>2</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (828).png" alt="" width="338"><figcaption></figcaption></figure></div>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (829).png" alt=""><figcaption></figcaption></figure></div>

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

Mesen, Mednafen, ares, jgenesis et BizHawk utilisent les raccourcis de RetroBat :

<table><thead><tr><th width="249.75">Action</th><th width="205.75">Manette</th><th>Clavier</th></tr></thead><tbody><tr><td>Quitter</td><td>HOTKEY + START</td><td><code>Échap</code></td></tr><tr><td>Pause</td><td>HOTKEY + SUD</td><td><code>P</code></td></tr><tr><td>Sauvegarde instantanée</td><td>HOTKEY + OUEST</td><td><code>F2</code></td></tr><tr><td>Chargement</td><td>HOTKEY + NORD</td><td><code>F4</code></td></tr><tr><td>Emplacement précédent / suivant</td><td>HOTKEY + Bas / Haut</td><td><code>F6</code> / <code>F7</code></td></tr><tr><td>Rembobiner (si activé)</td><td>HOTKEY + Gauche</td><td><code>Retour arrière</code></td></tr><tr><td>Avance rapide (maintenir)</td><td>HOTKEY + Droite</td><td><code>L</code></td></tr><tr><td>Capture d'écran</td><td>HOTKEY + R3</td><td><code>F8</code></td></tr><tr><td>Plein écran</td><td>HOTKEY + L3</td><td><code>F</code></td></tr></tbody></table>

jgenesis n'a pas de raccourci pour la capture d'écran.

BlastEm a ses propres raccourcis :

| Action                          | Manette                  | Clavier                |
| ------------------------------- | ------------------------ | ---------------------- |
| Quitter                         | HOTKEY + START           | `Échap`                |
| Menu de BlastEm                 | HOTKEY + SUD             | `F1`                   |
| Pause                           | HOTKEY + L3              | `P`                    |
| Sauvegarde instantanée          | HOTKEY + OUEST           | `F2`                   |
| Chargement                      | HOTKEY + NORD            | `F4`                   |
| Vitesse inférieure / supérieure | HOTKEY + Gauche / Droite | `Retour arrière` / `L` |
| Capture d'écran                 | HOTKEY + R3              | `F8`                   |

Avec Kega Fusion, seul HOTKEY + START (quitter) est configuré : les sauvegardes instantanées se font depuis son menu.

## Dossiers

<table><thead><tr><th width="324">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Cores libretro, Mesen, Mednafen, Kega Fusion : sauvegardes des jeux</td><td><code>saves\mastersystem</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><p><code>saves\mastersystem\libretro.&#x3C;core></code></p><p>(ex. <code>saves\mastersystem\libretro.genesis_plus_gx</code>)</p></td></tr><tr><td>Mesen : sauvegardes instantanées</td><td><code>saves\mastersystem\mesen\SaveStates</code></td></tr><tr><td>Mednafen : sauvegardes instantanées</td><td><code>saves\mastersystem\mednafen\sstates</code></td></tr><tr><td>Kega Fusion : sauvegardes instantanées</td><td><code>saves\mastersystem\kega-fusion\sstates</code></td></tr><tr><td>ares : sauvegardes des jeux et instantanées</td><td><code>saves\mastersystem\ares</code></td></tr><tr><td>BlastEm : sauvegardes des jeux et instantanées</td><td><code>saves\mastersystem\blastem\&#x3C;nom du jeu></code></td></tr><tr><td>jgenesis : sauvegardes des jeux</td><td><code>saves\mastersystem\jgenesis</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\mastersystem\bizhawk</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>Codes de triche</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\jgenesis</code> (jgenesis)</p><p><code>cheats\bizhawk\mastersystem</code> (BizHawk)</p></td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots\mesen</code></p><p><code>screenshots\mednafen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\kega-fusion</code></p><p><code>screenshots\bizhawk\mastersystem</code></p><p><code>screenshots</code> (BlastEm)</p></td></tr></tbody></table>

## Guides

### Light Phaser

Plusieurs jeux utilisent le pistolet Light Phaser (Operation Wolf, Rambo III, Gangster Town, Shooting Gallery, Safari Hunt, Wanted, Assault City…). Activez **PISTOLETS > ACTIVER LES PISTOLETS** avec l'un de ces émulateurs :

<table><thead><tr><th width="214">Émulateur</th><th>Réglages</th></tr></thead><tbody><tr><td>core genesis_plus_gx</td><td><strong>PISTOLETS > AFFICHER CIBLE</strong></td></tr><tr><td>core gearsystem</td><td><strong>PISTOLETS > AFFICHER CIBLE</strong></td></tr><tr><td>Mesen</td><td><strong>PISTOLETS > PORT DU PISTOLET</strong> (port 1 par défaut), <strong>MANETTE DANS L'AUTRE PORT</strong> (grenades d'Operation Wolf), <strong>AFFICHER CIBLE</strong></td></tr><tr><td>BizHawk</td><td>Clic droit : grenades (Operation Wolf)</td></tr></tbody></table>

Pour plus de détails, voir la page [**Pistolets**](../../../../controleurs/supported-controllers/lightguns/).

### Lunettes 3D (SegaScope 3-D)

Les jeux 3D (Space Harrier 3-D, Zaxxon 3-D, OutRun 3-D, Missile Defense 3-D, Maze Hunter 3-D, Blade Eagle 3-D, Poseidon Wars 3-D) affichent une image pour chaque œil, l'une après l'autre. Sans les lunettes, l'image scintille.

Avec le core gearsystem, choisissez **VIDÉO > LUNETTES 3D > OEIL GAUCHE** ou **OEIL DROIT** : seule l'image d'un œil est affichée, sans scintillement.



### Puce FM

Le module FM Sound Unit du Mark III (intégré à la Master System japonaise) joue une musique plus riche dans les jeux compatibles (Phantasy Star, Ys, Wonder Boy III, OutRun…).

<table><thead><tr><th width="227.75">Émulateur</th><th>Option</th></tr></thead><tbody><tr><td>core genesis_plus_gx</td><td><strong>AUDIO > ACTIVER LA PUCE FM</strong></td></tr><tr><td>core picodrive</td><td><strong>AUDIO > PUCE FM</strong> (désactivé par défaut)</td></tr><tr><td>core gearsystem</td><td><strong>AUDIO > DÉSACTIVER LA PUCE FM</strong> (puce active par défaut)</td></tr><tr><td>jgenesis</td><td><strong>AUDIO > ACTIVER LA PUCE FM</strong> (activé par défaut)</td></tr><tr><td>Mesen</td><td><strong>AUDIO > ACTIVER LA PUCE FM</strong> (activé par défaut)</td></tr><tr><td>Mednafen</td><td><strong>AUDIO > ACTIVER LE SON FM</strong></td></tr><tr><td>BizHawk</td><td><strong>AUDIO > ACTIVER LA PUCE FM</strong></td></tr></tbody></table>

### Autres manettes (paddle, Sports Pad)

Quelques jeux japonais se jouent au paddle (Alex Kidd BMX Trial, Woody Pop, Galactic Protector) et quelques autres au Sports Pad, une boule de commande (Great Ice Hockey). Choisissez la manette dans **CONTRÔLES > TYPE DE CONTRÔLEUR** :

<table><thead><tr><th width="205.25">Émulateur</th><th>Manettes</th></tr></thead><tbody><tr><td>core genesis_plus_gx</td><td><strong>MANETTE 2 BOUTONS</strong> (défaut), <strong>MANETTE 2 BOUTONS + MASTER-TAP</strong> (multijoueur), <strong>LIGHT PHASER</strong>, <strong>PADDLE CONTROL</strong>, <strong>SPORTS PAD</strong>, <strong>GRAPHIC BOARD</strong> (tablette de dessin)</td></tr><tr><td>core gearsystem</td><td><strong>SEGA MS/GG</strong>, <strong>SEGA LIGHT PHASER</strong>, <strong>PADDLE CONTROL</strong>, <strong>SPORTS PAD</strong></td></tr></tbody></table>

### Bordure noire à gauche

Beaucoup de jeux Master System laissent une colonne noire sur le bord gauche de l'écran, comme sur la vraie console. Pour la masquer :

<table><thead><tr><th width="231.5">Émulateur</th><th>Option</th></tr></thead><tbody><tr><td>core genesis_plus_gx</td><td><strong>VIDÉO > MASQUER LES BORDURES MASTER SYSTEM</strong> (<strong>GAUCHE UNIQUEMENT</strong> ou <strong>GAUCHE ET DROITE</strong>)</td></tr><tr><td>core gearsystem</td><td><strong>ÉMULATION > MASQUER LA BARRE DE GAUCHE</strong> (<strong>AUTO</strong> ou <strong>TOUJOURS</strong>)</td></tr><tr><td>jgenesis</td><td><strong>RENDU VISUEL > ROGNER À GAUCHE</strong></td></tr></tbody></table>

### Autres options utiles

<table><thead><tr><th width="217">Émulateur</th><th width="252.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td>cores genesis_plus_gx, picodrive, gearsystem, jgenesis, Mesen</td><td><strong>DÉSACTIVER LA LIMITE DE SPRITES</strong></td><td>Supprime les clignotements quand beaucoup d'objets sont à l'écran.</td></tr><tr><td>core picodrive</td><td><strong>ÉMULATION > MAPPING DES ROMS MASTER SYSTEM</strong></td><td>À changer seulement si un jeu (souvent coréen) ne démarre pas.</td></tr><tr><td>core genesis_plus_gx</td><td><strong>VIDÉO > SIGNAL VIDÉO ÉMULÉ</strong></td><td>Reproduit l'image d'une sortie composite, S-Vidéo ou RGB.</td></tr><tr><td>core gearsystem</td><td><strong>ÉMULATION > FORCER LE SYSTÈME</strong></td><td>Lance le jeu comme sur une Master System, quelle que soit son extension.</td></tr><tr><td>BlastEm</td><td><strong>ÉMULATION > MODÈLE DE CONSOLE</strong></td><td>Master System 1 ou 2.</td></tr><tr><td>jgenesis, Mesen</td><td><strong>ÉMULATION > MODÈLE DE CONSOLE</strong> / <strong>RÉVISION DE LA CONSOLE</strong></td><td>Master System 1 ou 2.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="321.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le Light Phaser ne fonctionne pas</td><td>Activez <strong>PISTOLETS > ACTIVER LES PISTOLETS</strong> avec genesis_plus_gx, gearsystem, Mesen ou BizHawk.</td></tr><tr><td>L'image scintille dans un jeu 3D</td><td>Voir <a href="master-system-mark-iii.md#lunettes-3d-segascope-3-d"><strong>Lunettes 3D</strong></a>.</td></tr><tr><td>Une colonne noire apparaît à gauche</td><td>Voir <a href="master-system-mark-iii.md#bordure-noire-a-gauche"><strong>Bordure noire à gauche</strong></a>.</td></tr><tr><td>Un jeu coréen ne démarre pas</td><td>Essayez picodrive et changez <strong>MAPPING DES ROMS MASTER SYSTEM</strong>.</td></tr><tr><td>Un jeu ne démarre pas avec fbneo</td><td>fbneo ne lit que les romsets au format FBNeo : utilisez genesis_plus_gx.</td></tr><tr><td>Un jeu <code>.gg</code> ou <code>.sg</code> n'apparaît pas</td><td>Les jeux Game Gear et SG-1000 se rangent dans <code>roms\gamegear</code> et <code>roms\sg1000</code>.</td></tr></tbody></table>
