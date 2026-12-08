---
description: Fairchild
---

# Channel F

<div align="left"><figure><img src="../../../.gitbook/assets/image (894).png" alt="" width="427"><figcaption></figcaption></figure></div>

## Présentation

La **Channel F** (Fairchild, 1976) est la première console à cartouches construite autour d'un microprocesseur, le Fairchild F8. Ses manettes ont une forme unique : une poignée surmontée d'un capuchon que l'on pousse, tire, incline et tourne. La console porte quatre boutons (TIME, MODE, HOLD, START) qui servent à choisir le jeu et ses réglages. Les jeux Hockey et Tennis sont intégrés. Une version redessinée, la **Channel F System II**, est sortie en 1979.

{% embed url="https://fr.wikipedia.org/wiki/Fairchild_Channel_F" %}

## En bref

<table><thead><tr><th width="281.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\channelf</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .rom .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: freechaf</td></tr><tr><td><strong>BIOS</strong></td><td><code>sl31253.bin</code> ou <code>sl90025.bin</code>, et <code>sl31254.bin</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: freechaf, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: freechaf</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="167.75">Émulateur</th><th width="141">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: freechaf</strong> (défaut)</td><td>Tout le monde</td><td>RetroAchievements, sauvegardes instantanées, boutons de la console à la manette.</td><td>—</td></tr><tr><td><strong>bizhawk: ChannelFHawk</strong></td><td>Utilisateurs de BizHawk</td><td>Choix du modèle (Channel F ou System II) et de la région, sauvegardes instantanées dans le menu de RetroBat.</td><td>RESET au clavier.</td></tr></tbody></table>

**En cas de doute, gardez libretro: freechaf.**

## BIOS

La console a deux puces de BIOS : PSU 1 et PSU 2.

<table><thead><tr><th width="136.5">Fichier</th><th width="84.5">Dossier</th><th width="339.25">md5</th><th>Rôle</th></tr></thead><tbody><tr><td><code>sl31253.bin</code></td><td><code>bios</code></td><td>ac9804d4c0e9d07e33472e3726ed15c3</td><td>PSU 1 de la Channel F</td></tr><tr><td><code>sl90025.bin</code></td><td><code>bios</code></td><td>95d339631d867c8f1d15a5f2ec26069d</td><td>PSU 1 de la Channel F System II</td></tr><tr><td><code>sl31254.bin</code></td><td><code>bios</code></td><td>da98f4bb3242ab80d76629021bb27585</td><td>PSU 2 (les deux modèles)</td></tr></tbody></table>

* Un des deux fichiers PSU 1 suffit. Avec les deux, freechaf utilise `sl90025.bin`.
* Avec BizHawk, le modèle choisi dans **ÉMULATION > MODÈLE DE CONSOLE** doit avoir son PSU 1 : `sl31253.bin` pour CHANNELF, `sl90025.bin` pour CHANNELF II.
* Sans BIOS, freechaf passe dans un mode expérimental (message à l'écran) : des jeux peuvent mal fonctionner.

## Quel format de jeu ?

<table><thead><tr><th width="204">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes. Le capuchon de la manette est réparti entre la croix et les boutons.

<table><thead><tr><th width="219.5">Manette RetroBat</th><th>libretro: freechaf</th><th>bizhawk: ChannelFHawk</th></tr></thead><tbody><tr><td>Croix Haut / Bas</td><td>Pousser vers l'avant / tirer vers soi</td><td>Pousser vers l'avant / tirer vers soi</td></tr><tr><td>Croix Gauche / Droite</td><td>Incliner à gauche / à droite</td><td>Incliner à gauche / à droite</td></tr><tr><td>SUD</td><td>Appuyer sur le capuchon</td><td>Tourner à droite</td></tr><tr><td>EST</td><td>Tourner à droite</td><td>Appuyer sur le capuchon</td></tr><tr><td>NORD</td><td>Soulever le capuchon</td><td>Soulever le capuchon</td></tr><tr><td>OUEST</td><td>Tourner à gauche</td><td>Tourner à gauche</td></tr><tr><td>START</td><td>Passer aux boutons de la console (voir ci-dessous)</td><td>START (console)</td></tr><tr><td>SELECT</td><td>Échanger les manettes gauche et droite</td><td>HOLD (console)</td></tr><tr><td>L3 / R3</td><td>—</td><td>TIME / MODE (console)</td></tr><tr><td>Clavier</td><td>—</td><td>RESET : <code>Retour arrière</code></td></tr></tbody></table>

<div align="left"><figure><img src="../../../.gitbook/assets/channelf.png" alt="" width="338"><figcaption></figcaption></figure></div>

### Boutons de la console avec freechaf

Les boutons TIME, MODE, HOLD et START de la console servent à lancer la partie et à choisir le jeu, la vitesse ou la durée.

1. Appuyez sur **START** : un bandeau des boutons de la console s'affiche.
2. Choisissez le bouton avec la croix **Gauche / Droite**.
3. Appuyez sur un bouton de la manette (SUD, EST, NORD ou OUEST) pour presser le bouton de la console.
4. Appuyez de nouveau sur **START** pour revenir à la manette de jeu.

### Jeux à la manette de droite

Sur la console, beaucoup de jeux se jouent à seul avec la manette de droite (joueur 2).

* Avec freechaf, appuyez sur **SELECT** pour échanger les manettes.
* Avec BizHawk, activez **CONTRÔLES > INVERSER LES MANETTES**.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. BizHawk utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="335.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core freechaf : sauvegardes instantanées</td><td><code>saves\channelf\libretro.freechaf</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\channelf\bizhawk\sstates\ChannelFHawk</code></td></tr><tr><td>BizHawk : captures d'écran</td><td><code>screenshots\bizhawk\channelf</code></td></tr></tbody></table>

## Guides

### Autres options utiles

| Émulateur             | Option                               | Effet                                 |
| --------------------- | ------------------------------------ | ------------------------------------- |
| bizhawk: ChannelFHawk | **ÉMULATION > MODÈLE DE CONSOLE**    | CHANNELF (par défaut) ou CHANNELF II. |
| bizhawk: ChannelFHawk | **ÉMULATION > RÉGION DE LA CONSOLE** | NTSC (par défaut) ou PAL.             |

## Problèmes connus

<table><thead><tr><th width="316.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Message « Couldn't load BIOS » avec freechaf</td><td>Placez <code>sl31254.bin</code> et <code>sl31253.bin</code> (ou <code>sl90025.bin</code>) dans <code>bios</code>.</td></tr><tr><td>La manette ne fait rien</td><td>Le jeu attend la manette de droite : voir <a href="channel-f.md#jeux-a-la-manette-de-droite"><strong>Jeux à la manette de droite</strong></a>.</td></tr><tr><td>Le jeu reste sur l'écran de choix</td><td>Lancez la partie avec les boutons de la console : voir <a href="channel-f.md#boutons-de-la-console-avec-freechaf"><strong>Boutons de la console avec freechaf</strong></a>.</td></tr></tbody></table>
