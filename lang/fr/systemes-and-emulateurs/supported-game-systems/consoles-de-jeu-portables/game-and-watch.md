---
description: G&W
---

# Game & Watch

<div align="left"><figure><img src="../../../.gitbook/assets/image (814).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

Les **Game & Watch** sont les jeux électroniques de poche de Nintendo, sortis de 1980 à 1991. Imaginés par Gunpei Yokoi, ils affichent des figures fixes sur un écran à cristaux liquides (LCD) et servent aussi de montre et de réveil, d'où leur nom. Chaque appareil ne contient qu'un jeu, avec deux niveaux de difficulté : **Game A** et **Game B**.

Une soixantaine de modèles sont sortis, en plusieurs formats : Silver et Gold, Wide Screen, Multi Screen (deux écrans, l'ancêtre de la Nintendo DS), Table Top, Panorama, Micro Vs. System… Parmi les plus connus : Ball, Fire, Octopus, Parachute, Oil Panic, Donkey Kong, Donkey Kong Jr., Mario Bros., Zelda. La croix directionnelle, inventée pour Donkey Kong (1982), a ensuite été reprise sur toutes les manettes de Nintendo.

{% embed url="https://fr.wikipedia.org/wiki/Game_and_Watch" %}

## En bref

<table><thead><tr><th width="275.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\gameandwatch</code></td></tr><tr><td><strong>Extensions</strong></td><td>.mgw .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: gw</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis ; pas avec libretro: gw</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

Les deux familles d'émulateurs n'utilisent pas les mêmes fichiers : un jeu `.mgw` ne marche qu'avec **libretro: gw**, un jeu MAME (`.zip`) qu'avec MAME.

<table><thead><tr><th width="151.5">Émulateur</th><th width="182">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: gw</strong> (défaut)</td><td>Tout le monde</td><td>Simulateurs prêts à jouer : décor de l'appareil compris, menu à la manette pour Game A / Game B / Time, zoom sur l'écran. Joue aussi des jeux LCD d'autres marques.</td><td>Une soixantaine de jeux seulement (fichiers <code>.mgw</code>). Pas de sauvegarde instantanée ni de jeu en réseau.</td></tr><tr><td><strong>libretro: mame</strong></td><td>Collection complète</td><td>Émulation de la vraie puce de chaque jeu : tous les Game &#x26; Watch. Sauvegardes instantanées, jeu en réseau.</td><td>Romsets MAME, et fichier d'artwork à ajouter pour avoir le décor.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>Mêmes jeux que libretro: mame, avec MAME autonome.</td><td>Sauvegardes instantanées par raccourcis. Game B et Time au clavier.</td></tr></tbody></table>

**En cas de doute, gardez libretro: gw** pour les jeux qu'il connaît, et prenez MAME pour les autres.

Les autres jeux LCD (Tiger, Konami, Bandai…) en romsets MAME vont plutôt dans le système **LCD Games**. Pour plus de détails, voir la page [**LCD Games**](lcd-games.md).

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="118.25">Format</th><th width="136.5">Émulateur</th><th>Description</th></tr></thead><tbody><tr><td><strong>.mgw</strong></td><td>libretro: gw</td><td>Simulateur d'un jeu (d'après ceux de MADrigal). Les jeux sont dans le pack « Handheld Electronic Game » du buildbot libretro (dossier <code>assets/cores/HandheldElectronicGame</code>).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>MAME</td><td>Romset MAME du jeu (par exemple <code>gnw_dkong.zip</code>). Un <code>.mgw</code> compressé marche aussi avec libretro: gw.</td></tr></tbody></table>

<details>

<summary>Jeux du pack libretro: gw</summary>

```
Armor Battle
Banana (Time & Fun)
Baseball (Explorer Time & Fun)
Bomb Fight (Mini Time & Fun)
Caccia al Ladro (Mini Time & Fun)
Cessate il Fuoco (Mini Time & Fun)
Chicky Woggy (Arcade Time & Fun)
Chicky Woggy (Electronic Tini-Arcade)
Condor (Time & Fun)
Crazy Chewy (Electronic Tini-Arcade)
Defendo (Explorer Time & Fun)
Donkey Angler (LCD Card Game)
Donkey Kong
Donkey Kong (Multi Screen)
Donkey Kong Circus (Panorama Screen)
Donkey Kong II (Multi Screen)
Donkey Kong Jr.
Donkey Kong Jr. (Panorama Screen)
Donkey Kong Jr. (Table Top)
Dungeons & Dragons Computer Fantasy Game (Arcade)
Egg (Wide Screen)
Engine Room (Explorer Time & Fun)
Escape (Time & Fun)
Explorers of Space
Fowling
Frog Boaster
Galaxy II
Grab Man (Game & Time)
Hippo Teeth (Mini Time & Fun)
Hippo Teeth (Sporty Time & Fun)
Hot Line (Mini Time & Fun)
Hot Line (Sporty Time & Fun)
Las Vegas (LCD Game Digital)
Lifeboat (Multi Screen)
Mario Bros. (Multi Screen)
Mario's Bombs Away (Panorama Screen)
Mickey Mouse (Panorama Screen)
Mickey Mouse (Wide Screen)
Monkey (Time & Fun)
Monkey Jump (Arcade Time & Fun)
Motor Cross
Pac Man
Pancake (Time & Fun)
Parachute (Wide Screen)
Penguin Land (LSI Game Double Play)
Pirate (Time & Fun)
Roller Coaster (Explorer Time & Fun)
Safari (Time & Fun)
Sleep Walker (Time & Fun)
Snoopy (Panorama Screen)
Snoopy (Table Top)
Snoopy Tennis (Wide Screen)
Sub Chase
Tennis Menace (Sporty Time & Fun)
Tom & Jerry Popper (LCD Card Game)
Towering Rescue (LCD Card Game)
Tron
Turtle Bridge (Wide Screen)
Wild Man Jump (Electronic Tini-Arcade)
```

</details>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. Les boutons de jeu changent d'un jeu à l'autre.

### libretro: gw

Seuls les boutons qui servent à jouer sont placés sur la manette (croix directionnelle et boutons). Les boutons de l'appareil passent par un menu :

<table><thead><tr><th width="225.25">Manette RetroBat</th><th>Action</th></tr></thead><tbody><tr><td>START</td><td>Affiche ou cache l'aide : les boutons du jeu sur la manette</td></tr><tr><td>SELECT</td><td>Ouvre le menu, puis passe au choix suivant (Game A, Game B, Time, Zoom…)</td></tr><tr><td>START (menu ouvert)</td><td>Valide le choix</td></tr></tbody></table>

Le jeu se joue aussi à la souris : un clic sur un bouton de l'appareil l'actionne.

### MAME (libretro: mame et mame64)

<table><thead><tr><th width="317.75">Manette RetroBat</th><th>Game &#x26; Watch</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix ou boutons de direction</td></tr><tr><td>SUD, EST…</td><td>Boutons d'action du jeu</td></tr><tr><td>START</td><td>Game A</td></tr><tr><td>L3</td><td>ACL (remise à zéro)</td></tr></tbody></table>

Avec **mame64**, **Game B** est sur la touche **2** du clavier et **Time** sur la touche **5**.

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                              | Dossier                              |
| ---------------------------------------------------- | ------------------------------------ |
| libretro: gw : sauvegardes (meilleurs scores)        | `saves\gameandwatch`                 |
| libretro: mame : sauvegardes instantanées            | `saves\gameandwatch\libretro.mame`   |
| libretro: mame : sauvegardes des jeux, configuration | `saves\mame\nvram`, `saves\mame\cfg` |
| MAME : sauvegardes des jeux                          | `saves\mame\nvram`                   |
| MAME : sauvegardes instantanées                      | `saves\mame\states`                  |
| MAME : configuration des touches                     | `saves\mame\cfg`                     |
| Artwork (décor des jeux MAME)                        | `saves\mame\artwork`                 |
| Captures d'écran                                     | `screenshots`                        |

## Guides

### Jouer avec MAME

1. Copiez le romset MAME du jeu (par exemple `gnw_dkong.zip`) dans `roms\gameandwatch`.
2. Copiez son artwork (un `.zip` au même nom, par exemple `gnw_dkong.zip`) dans `saves\mame\artwork`. Sans lui, le jeu tourne, mais seuls les segments de l'écran LCD s'affichent, sans le décor.
3. Mettez à jour la liste des jeux, puis choisissez **libretro: mame** ou **mame64** pour ce jeu (options avancées du jeu). Pour plus de détails, voir la page [**Configuration des systèmes et des jeux**](../../../navigation/configuration-des-systemes-et-des-jeux.md).

### Autres options utiles

| Émulateur              | Option                                    | Effet                                     |
| ---------------------- | ----------------------------------------- | ----------------------------------------- |
| libretro: mame, mame64 | **RENDU VISUEL > DÉSACTIVER DÉCORATIONS** | Affiche l'écran LCD seul, sans l'artwork. |

## Problèmes connus

<table><thead><tr><th width="335.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Un jeu <code>.zip</code> ne démarre pas</td><td>C'est un romset MAME : libretro: gw ne lit que les <code>.mgw</code>. Choisissez <strong>libretro: mame</strong> ou <strong>mame64</strong> pour ce jeu.</td></tr><tr><td>Jeu MAME sans décor, seulement l'écran LCD</td><td>Ajoutez l'artwork du jeu dans <code>saves\mame\artwork</code>, au même nom que le romset, et vérifiez que <strong>DÉSACTIVER DÉCORATIONS</strong> n'est pas activé.</td></tr><tr><td>Pas de sauvegarde instantanée avec libretro: gw</td><td>Le core ne les gère pas. Utilisez <strong>libretro: mame</strong>.</td></tr><tr><td>mame64 : Game B ou Time ne répond pas</td><td>Touches <strong>2</strong> (Game B) et <strong>5</strong> (Time) du clavier.</td></tr></tbody></table>
