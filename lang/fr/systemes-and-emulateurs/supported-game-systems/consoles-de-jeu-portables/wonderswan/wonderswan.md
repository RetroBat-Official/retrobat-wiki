---
description: Bandai
---

# WonderSwan

<div align="left"><figure><img src="../../../../.gitbook/assets/image (816).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

La **WonderSwan** est une console portable de Bandai, sortie en mars 1999 au Japon uniquement. Elle est conçue par Koto Laboratory, la société de Gunpei Yokoi, le créateur du Game Boy. Petite, légère et très économe (une seule pile AA), elle a un écran monochrome et se tient à l'horizontale ou à la verticale : elle a deux croix (**X** et **Y**) et deux boutons **A** et **B**.

Sa ludothèque monochrome compte une centaine de jeux : Gunpey, Klonoa: Moonlight Museum, Makaimura, Rockman & Forte: Mirai kara no Chōsensha, Judgement Silversword, Digimon Adventure… La **WonderSwan Color** lui succède en 2000 et a son propre système dans RetroBat (voir la page [**WonderSwan Color**](wonderswan-color.md)).

{% embed url="https://fr.wikipedia.org/wiki/WonderSwan" %}

## En bref

<table><thead><tr><th width="265.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\wswan</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ws .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mednafen_wswan</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>core libretro, BizHawk ; Mednafen et ares par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>core libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non (console à un joueur, câble de liaison non émulé)</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                              | Pour qui ?               | Points forts                                                                                                                                                                                     | Limites                                                            |
| -------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| **libretro: mednafen\_wswan** (défaut) | Tout le monde            | Beetle WonderSwan, la version libretro de l'émulation WonderSwan de Mednafen : fiable, rotation de l'écran et des touches pour les jeux à la verticale, palettes de couleurs, RetroAchievements. | —                                                                  |
| **mednafen** (autonome)                | Utilisateurs de Mednafen | Même émulation que le core, avec des boutons de tir automatique et une disposition verticale.                                                                                                    | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis. |
| **ares**                               | Puristes                 | Émulation très précise, avec la ROM de démarrage de la console.                                                                                                                                  | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis. |
| **bizhawk: Cygne**                     | Utilisateurs de BizHawk  | Émulation de Mednafen dans BizHawk, RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.                                                                                        | —                                                                  |

**En cas de doute, gardez libretro: mednafen\_wswan.**

## BIOS

Aucun BIOS n'est nécessaire. ares a la ROM de démarrage de la console intégrée.

## Quel format de jeu ?

Les jeux sont des fichiers `.ws`, éventuellement compressés en `.zip` ou `.7z` (un jeu par archive). Tous les émulateurs les lisent.

### WonderSwan ou WonderSwan Color ?

RetroBat a deux systèmes, `wswan` et `wswanc`, avec les mêmes émulateurs. Rangez les jeux `.ws` dans `roms\wswan` et les jeux `.wsc` dans `roms\wswanc`.

* Avec les cores libretro, Mednafen et BizHawk, l'émulateur choisit tout seul la console d'après le jeu.
* Avec **ares**, le système choisit la console émulée : `wswan` émule la WonderSwan monochrome et ne lit que les `.ws`.

## Contrôles

RetroBat configure automatiquement les manettes. La console a deux croix, **X** (les directions des jeux à l'horizontale) et **Y**, deux boutons **A** et **B**, et un bouton **Start**.

Jeux à l'horizontale (la plupart des jeux) :

| Manette RetroBat     | cores libretro                    | mednafen            | ares     | bizhawk  |
| -------------------- | --------------------------------- | ------------------- | -------- | -------- |
| Croix directionnelle | Croix X                           | Croix X             | Croix X  | Croix X  |
| Stick gauche         | —                                 | Croix Y             | —        | —        |
| EST                  | A                                 | A                   | A        | A        |
| SUD                  | B                                 | B                   | B        | B        |
| NORD                 | —                                 | A (tir automatique) | —        | —        |
| OUEST                | —                                 | B (tir automatique) | —        | —        |
| START                | Start                             | Start               | Start    | Start    |
| SELECT               | Rotation de l'écran (mode manuel) | —                   | —        | —        |
| L1                   | Y gauche                          | —                   | Y haut   | Y gauche |
| R1                   | Y droite                          | —                   | Y bas    | Y droite |
| L2                   | Y bas                             | —                   | Y droite | Y bas    |
| R2                   | Y haut                            | —                   | Y gauche | Y haut   |

Jeux à la verticale (console tournée d'un quart de tour) : la croix Y sert de croix, la croix X de boutons.

| Manette RetroBat                        | cores libretro (portrait) | mednafen (CONTRÔLEUR INTÉGRÉ (VERTICAL)) | bizhawk |
| --------------------------------------- | ------------------------- | ---------------------------------------- | ------- |
| Croix directionnelle                    | Croix Y                   | Croix Y                                  | Croix Y |
| Boutons de face (SUD, EST, OUEST, NORD) | Croix X                   | A (EST), B (SUD), A' (NORD), B' (OUEST)  | Croix X |
| Stick droit                             | —                         | Croix X                                  | —       |
| L1                                      | A                         | —                                        | —       |
| R1                                      | B                         | —                                        | —       |
| START                                   | Start                     | Start                                    | Start   |

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Mednafen, ares et BizHawk utilisent les raccourcis communs de RetroBat (sauvegarde et chargement instantanés, capture d'écran, avance rapide…). Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="346.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\wswan</code></td></tr><tr><td>Core libretro, Mednafen : sauvegardes des jeux</td><td><code>saves\wswan</code></td></tr><tr><td>Core libretro : sauvegardes instantanées</td><td><code>saves\wswan\libretro.mednafen_wswan</code></td></tr><tr><td>Mednafen : sauvegardes instantanées</td><td><code>saves\wswan\mednafen\sstates</code></td></tr><tr><td>ares : sauvegardes des jeux et instantanées</td><td><code>saves\wswan\ares</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\wswan\bizhawk</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\wswan\bizhawk\sstates\Cygne</code></td></tr><tr><td>Captures d'écran (Mednafen, ares, BizHawk)</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\bizhawk\wswan</code></p></td></tr></tbody></table>

## Guides

### Jeux à la verticale

Certains jeux se jouent console tournée (Gunpey, Judgement Silversword…) : l'image et les touches doivent tourner.

* Core libretro : **VIDÉO > ROTATION DE L'ÉCRAN**. **MANUEL** (défaut) : SELECT tourne l'écran et les touches. **PORTRAIT** ou **PAYSAGE** fixe l'orientation. **CONTRÔLES > PIVOTER LES CONTRÔLES** suit l'orientation de l'écran, sauf si vous la forcez.
* Mednafen : **CONTRÔLES > TYPE DE CONTRÔLEUR > CONTRÔLEUR INTÉGRÉ (VERTICAL)**.
* ares : orientation de l'écran dans le menu de ares.

### Langue de la console

La console garde une langue (anglais ou japonais) dans sa mémoire. Seul Digimon Tamers - Battle Spirit est connu pour la lire. RetroBat règle l'**anglais** par défaut :

* core libretro : **ÉMULATION > LANGUE DE LA CONSOLE** (avec un core récent) ;
* Mednafen : **ÉMULATION > LANGUE** ;
* BizHawk : **ÉMULATION > LANGUE DE LA CONSOLE**.

### RetroAchievements

Les jeux WonderSwan et WonderSwan Color sont dans la même catégorie de RetroAchievements. Le core mednafen\_wswan et BizHawk sont compatibles. Pour plus de détails, voir la page [**RetroAchievements**](../../../../utilisation-avancee/retroachievements.md).

### Autres options utiles

<table><thead><tr><th width="132">Émulateur</th><th width="233">Option</th><th>Effet</th></tr></thead><tbody><tr><td>core libretro</td><td><strong>RENDU VISUEL > PALETTE DE COULEURS</strong></td><td>Couleurs des jeux monochromes : <strong>NIVEAUX DE GRIS</strong> (défaut), écran de la WonderSwan, de la WonderSwan Color, de la SwanCrystal, du Game Boy…</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="339">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>L'image est couchée, ou les directions sont décalées d'un quart de tour</td><td>Jeu à la verticale : voir <a href="wonderswan.md#jeux-a-la-verticale"><strong>Jeux à la verticale</strong></a>.</td></tr><tr><td>Un jeu ne démarre pas avec ares</td><td>C'est un jeu WonderSwan Color (<code>.wsc</code>) : rangez-le dans <code>roms\wswanc</code>.</td></tr><tr><td>Un jeu propose un mode à deux joueurs par câble</td><td>Le câble de liaison entre deux consoles n'est émulé par aucun émulateur.</td></tr></tbody></table>
