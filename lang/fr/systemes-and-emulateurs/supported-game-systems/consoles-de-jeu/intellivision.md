---
description: Mattel Electronics
---

# Intellivision

<div align="left"><figure><img src="../../../.gitbook/assets/image (823).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

L'**Intellivision** est la console de salon de **Mattel Electronics**, sortie en 1979 aux États-Unis. Ses manettes, fixées à la console, ont un disque à 16 directions, quatre boutons latéraux et un pavé numérique de 12 touches, sur lequel on glisse des caches propres à chaque jeu. L'extension **ECS** (Entertainment Computer System) lui ajoute un clavier et de la musique, l'**Intellivoice** de la synthèse vocale. Mattel arrête la console en 1984, INTV Corporation la vend jusqu'en 1990.

Sa ludothèque compte environ 125 jeux : Astrosmash, Utopia, Night Stalker, B-17 Bomber, Burgertime, Lock'n'Chase, Advanced Dungeons & Dragons, Major League Baseball, Shark! Shark!, Thin Ice…

{% embed url="https://fr.wikipedia.org/wiki/Intellivision" %}

## En bref

<table><thead><tr><th width="286.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\intellivision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.int .bin .rom .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: freeintv</td></tr><tr><td><strong>BIOS</strong></td><td><code>exec.bin</code> et <code>grom.bin</code> (obligatoires)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>core libretro, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>core libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>core libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="165">Émulateur</th><th width="156.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: freeintv</strong> (défaut)</td><td>Tout le monde</td><td>Simple, mini-pavé numérique à l'écran, RetroAchievements, jeu en réseau.</td><td>Pas d'ECS ni d'Intellivoice.</td></tr><tr><td><strong>jzintv</strong></td><td>Utilisateurs de jzIntv</td><td>Émulateur de référence : ECS, Intellivoice, jeux homebrew récents (mémoire GRAM étendue), mode PAL.</td><td>Pas de sauvegardes instantanées. Seul le raccourci Quitter est configuré.</td></tr><tr><td><strong>bizhawk: IntelliHawk</strong></td><td>Utilisateurs de BizHawk</td><td>RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.</td><td>—</td></tr></tbody></table>

**En cas de doute, gardez libretro: freeintv.**

## BIOS

<table><thead><tr><th width="109">Fichier</th><th width="87.25">Dossier</th><th width="328.75">MD5</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>exec.bin</code></td><td><code>bios</code></td><td>62e761035cb657903761800f4437b8af</td><td>Tous les émulateurs (Executive ROM)</td></tr><tr><td><code>grom.bin</code></td><td><code>bios</code></td><td>0cd5946c6473e42e8e4c2137785e427f</td><td>Tous les émulateurs (Graphics ROM)</td></tr><tr><td><code>ecs.bin</code></td><td><code>bios</code></td><td>—</td><td>jzIntv, avec <strong>ACTIVER L'ECS</strong> (facultatif)</td></tr></tbody></table>

Les fichiers doivent porter exactement ces noms.

## Quel format de jeu ?

<table><thead><tr><th width="161.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.int</strong>, <strong>.rom</strong></td><td>Image d'une cartouche.</td></tr><tr><td><strong>.bin</strong></td><td>Image d'une cartouche. Avec jzIntv, un fichier <code>.cfg</code> du même nom peut l'accompagner (plan de la mémoire de la cartouche) : gardez-les ensemble.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive, avec son <code>.cfg</code> s'il en a un).</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs, pour deux joueurs.

<table><thead><tr><th width="251.5">Manette RetroBat</th><th>libretro: freeintv</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Disque (8 directions)</td></tr><tr><td>Stick gauche</td><td>Disque (16 directions)</td></tr><tr><td>Stick droit</td><td>Pavé numérique (touches 1 à 9)</td></tr><tr><td>EST</td><td>Bouton d'action gauche</td></tr><tr><td>SUD</td><td>Bouton d'action droit</td></tr><tr><td>OUEST</td><td>Bouton d'action du haut</td></tr><tr><td>NORD</td><td>Dernière touche du pavé utilisée (par exemple l'hyperespace d'Astrosmash)</td></tr><tr><td>L1 / R1</td><td>Mini-pavé numérique à l'écran</td></tr><tr><td>L2</td><td>Pavé : Clear</td></tr><tr><td>R2</td><td>Pavé : Enter</td></tr><tr><td>L3</td><td>Pavé : 0</td></tr><tr><td>R3</td><td>Pavé : 5</td></tr><tr><td>START</td><td>Pause</td></tr><tr><td>SELECT</td><td>Inverser les manettes gauche et droite</td></tr></tbody></table>

Certains jeux lisent la manette de gauche, d'autres celle de droite : avec une seule manette, SELECT (freeintv), **CONTRÔLES > INVERSER LES MANETTES** (BizHawk) ou **CONTRÔLES > UTILISER LA MANETTE DROITE POUR LE JOUEUR 1** (jzIntv) passent de l'une à l'autre.



Avec jzIntv, le menu **CONFIGURATION DES TOUCHES** choisit l'action de chaque bouton, et **CONTRÔLES > UTILISER SON PROPRE FICHIER KBHACK** charge votre propre fichier de touches.

### Raccourcis

freeintv utilise les raccourcis standards de RetroArch. BizHawk utilise les raccourcis communs de RetroBat. Avec jzIntv, seul HOTKEY + START (quitter) est configuré. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="321.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\intellivision</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>freeintv : sauvegardes instantanées</td><td><code>saves\intellivision\libretro.freeintv</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\intellivision\bizhawk\sstates\IntelliHawk</code></td></tr><tr><td>BizHawk : captures d'écran</td><td><code>screenshots\bizhawk\intellivision</code></td></tr><tr><td>jzIntv : options par jeu</td><td><p><code>roms\intellivision\&#x3C;jeu>.commands</code></p><p><code>roms\intellivision\default.commands</code></p></td></tr></tbody></table>

## Guides

### Options de jzIntv par jeu (fichier .commands)

Un fichier texte `<nom du jeu>.commands` à côté du jeu (ou `default.commands` pour tous les jeux) donne à jzIntv ses propres arguments, un ou plusieurs par ligne (par exemple `-s1` pour l'ECS ou `-v1` pour l'Intellivoice). Il remplace les options **ECS**, **PAL**, **RÉSOLUTION D'ÉCRAN** et **TAILLE DE LA GRAM** de RetroBat. Les arguments sont ceux de la documentation de jzIntv.

### Autres options utiles

<table><thead><tr><th width="110.75">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>jzIntv</td><td><strong>ÉMULATION > ACTIVER L'ECS</strong></td><td>Extension ECS (demande <code>ecs.bin</code>).</td></tr><tr><td>jzIntv</td><td><strong>ÉMULATION > FORCER PAL</strong></td><td>Jeux européens à 50 Hz.</td></tr><tr><td>jzIntv</td><td><strong>ÉMULATION > TAILLE DE LA GRAM</strong></td><td>Mémoire graphique étendue de certains jeux homebrew.</td></tr><tr><td>BizHawk</td><td><strong>CONTRÔLES > TYPE DE CONTRÔLEUR</strong></td><td>Disque analogique ou manette standard.</td></tr></tbody></table>

## Problèmes connus

| Problème                                                                    | Solution                                                                                                        |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Le jeu ne démarre pas ou « grom.bin or exec.bin not found in bios folder! » | `exec.bin` ou `grom.bin` manque dans `bios`, ou il n'a pas exactement ce nom.                                   |
| La manette ne répond pas                                                    | Le jeu lit l'autre manette : appuyez sur SELECT (freeintv) ou voir [**Contrôles**](intellivision.md#controles). |
| Un jeu `.bin` plante ou s'affiche mal avec jzIntv                           | Le fichier `.cfg` du jeu manque : il doit être à côté du `.bin`, avec le même nom.                              |
| Un jeu ECS ou Intellivoice ne fonctionne pas                                | Utilisez jzIntv avec **ACTIVER L'ECS** (et `ecs.bin`), ou un fichier `.commands`.                               |
