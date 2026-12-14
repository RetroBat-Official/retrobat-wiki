---
description: MAME Team
---

# HomeBrew MAME

<div align="left"><figure><img src="../../../.gitbook/assets/image (938).png" alt="" width="492"><figcaption></figcaption></figure></div>

## Présentation

**HBMAME** (HomeBrew MAME) est une version dérivée de MAME, tenue par Robbbert, un des développeurs de MAME. Elle lance ce que MAME refuse d'intégrer : des **hacks** de jeux d'arcade (versions modifiées de Street Fighter II, de jeux Neo Geo ou de DoDonPachi…), des **homebrews** (jeux amateurs pour des cartes d'arcade) et des traductions.

HBMAME est figé sur une ancienne version de MAME et a ses propres romsets : un romset doit correspondre à la version d'HBMAME fournie par RetroBat.

{% embed url="https://arcade.mameworld.info/hbmame/index.html" %}

## En bref

<table><thead><tr><th width="294"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\hbmame</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .hb</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>hbmame</td></tr><tr><td><strong>BIOS</strong></td><td>Selon le jeu (voir BIOS)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; HBMAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr><tr><td><strong>Pistolets</strong></td><td>hbmame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="149">Émulateur</th><th width="159.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>hbmame</strong> (défaut)</td><td>Tout le monde</td><td>Lance tous les jeux du romset HBMAME. Mêmes options et mêmes raccourcis que MAME.</td><td>—</td></tr><tr><td><strong>libretro: mame</strong></td><td>Jeux qui existent aussi dans MAME</td><td>Shaders, décorations, jeu en réseau.</td><td>C'est MAME, pas HBMAME : les hacks et homebrews propres à HBMAME ne démarrent pas.</td></tr></tbody></table>

**En cas de doute, gardez hbmame.**

## BIOS

Comme avec MAME, certains jeux ont besoin d'un romset de BIOS ou de « device » partagé : `neogeo.zip` pour les jeux Neo Geo, `qsound.zip` pour les jeux CPS-2, etc. Prenez-les dans le romset HBMAME : son `neogeo.zip`, par exemple, contient des BIOS que celui de MAME n'a pas.

Placez-les à la **racine du dossier** `bios` ou à côté des jeux dans `roms\hbmame`. HBMAME cherche dans les deux.

RetroBat ne vérifie pas la présence de ces BIOS.

## Quel format de jeu ?

<table><thead><tr><th width="106.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong></td><td>Le romset du jeu. Ne le renommez pas et ne le décompressez pas.</td></tr><tr><td><strong>.hb</strong></td><td>Fichier vide qui lance un clone rangé dans le romset de son jeu parent (voir Guides).</td></tr><tr><td>.chd</td><td>Disque dur ou CD d'un jeu. Il se place dans un dossier au nom du jeu, à côté du romset.</td></tr></tbody></table>

Certains jeux utilisent des **samples** (sons enregistrés), à placer dans `bios\hbmame\samples`.

Pour les types de romsets (merged, split, non-merged) et les fichiers CHD, voir la page [**Le Guide Arcade**](../../arcade-guide.md).

## Contrôles

RetroBat configure automatiquement les manettes, avec la disposition par défaut de MAME :

| Bouton de la borne | Manette RetroBat                    | Clavier     |
| ------------------ | ----------------------------------- | ----------- |
| Directions         | Croix directionnelle / stick gauche | Flèches     |
| Bouton 1           | OUEST                               | CTRL gauche |
| Bouton 2           | SUD                                 | ALT gauche  |
| Bouton 3           | EST                                 | ESPACE      |
| Bouton 4           | NORD                                | MAJ gauche  |
| Bouton 5           | L1                                  | Z           |
| Bouton 6           | R1                                  | X           |
| Bouton 7           | L2                                  | C           |
| Bouton 8           | R2                                  | V           |
| Crédit             | SELECT                              | 5           |
| Start              | START                               | 1           |
| Service            | L3                                  | 9           |
| Test               | R3                                  | 0           |

Avec **hbmame**, cette disposition vaut pour tous les jeux : les configurations dédiées jeu par jeu de RetroBat ne servent qu'à MAME. Sur un stick arcade, réglez **CONTRÔLES > DISPOSITION DES BOUTONS** selon votre panneau. L'option **CONTRÔLES > TEST/SERVICE SUR L3/R3** retire le test et le service de la manette.

Avec **libretro: mame**, les boutons sont réglés comme sur la page [**MAME**](mame.md).

Pour corriger les boutons d'un jeu ou utiliser un profil de contrôleur, voir la page [**Configuration des touches MAME**](../../../controleurs/configuration-des-touches-specifique-par-emulateur/configuration-des-touches-mame64.md) : elle vaut aussi pour HBMAME, avec les dossiers `saves\hbmame` (voir [**Dossiers**](homebrew-mame.md#dossiers)).

### Pistolets

Avec hbmame, activez **PISTOLETS > ACTIVER LES PISTOLETS**. Les options sont les mêmes qu'avec MAME (voir la page [**MAME**](mame.md)).

### Raccourcis

**hbmame**

<table><thead><tr><th width="197">Raccourci</th><th width="228.75">Action</th><th>Clavier</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Quitter</td><td>ÉCHAP</td></tr><tr><td>HOTKEY + SUD</td><td>Menu d'HBMAME</td><td>TAB</td></tr><tr><td>HOTKEY + OUEST</td><td>Sauvegarde instantanée</td><td>F2</td></tr><tr><td>HOTKEY + NORD</td><td>Chargement instantané</td><td>F4</td></tr><tr><td>HOTKEY + DROITE</td><td>Avance rapide</td><td>ESPACE</td></tr><tr><td>HOTKEY + GAUCHE</td><td>Retour en arrière</td><td>RETOUR ARRIÈRE</td></tr><tr><td>HOTKEY + R1</td><td>Tilt</td><td>T</td></tr><tr><td>—</td><td>Pause</td><td>P</td></tr></tbody></table>

**libretro: mame** utilise les raccourcis RetroArch (voir la page [**Raccourcis**](../../../navigation/hotkeys.md)).

## Dossiers

<table><thead><tr><th width="282.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>BIOS et devices</td><td><code>bios</code> (à la racine) ou <code>roms\hbmame</code></td></tr><tr><td>Samples</td><td><code>bios\hbmame\samples</code></td></tr><tr><td>Fichiers ini</td><td><code>bios\hbmame\ini</code></td></tr><tr><td>Listes de logiciels (hash)</td><td><code>bios\hbmame\hash</code></td></tr><tr><td>Réglages par jeu (cfg)</td><td><code>saves\hbmame\cfg</code></td></tr><tr><td>Profils de contrôleur</td><td><code>saves\hbmame\ctrlr</code></td></tr><tr><td>Mémoire des bornes (NVRAM)</td><td><code>saves\hbmame\nvram</code></td></tr><tr><td>Sauvegardes instantanées</td><td><code>saves\hbmame\states</code></td></tr><tr><td>Vos artworks</td><td><code>saves\hbmame\artwork</code></td></tr><tr><td>Codes de triche</td><td><code>cheats\hbmame</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Lancer un clone d'un romset merged

Dans un romset **merged**, un jeu et toutes ses variantes (clones, hacks) sont dans un seul fichier : `ddonpach.zip` contient DoDonPachi et son hack « Arrange » (`ddonpacha`). EmulationStation n'affiche alors que le jeu parent.

Pour lancer un clone :

1. Gardez le romset parent (`ddonpach.zip`) dans `roms\hbmame`.
2. À côté, créez un fichier vide qui porte le nom du clone, avec l'extension `.hb` : `ddonpacha.hb`.
3. Mettez à jour la liste des jeux : le clone apparaît et se lance avec hbmame, qui trouve ses fichiers dans le romset parent.

Avec un romset **split** ou **non-merged**, chaque clone a son propre fichier `.zip` : il n'y a rien à faire.

<div align="left"><figure><img src="../../../.gitbook/assets/image (940).png" alt=""><figcaption></figcaption></figure></div>

### Vérifier un romset

HBMAME a sa propre interface, `emulators\hbmame\hbmameui.exe`. Lancée hors de RetroBat, elle peut auditer vos romsets : un jeu marqué en rouge ne démarrera pas (fichier manquant ou romset d'une autre version).

## Problèmes connus

<table><thead><tr><th width="355.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td>Le romset ne correspond pas à la version d'HBMAME, ou un BIOS manque (voir <a href="homebrew-mame.md#bios"><strong>BIOS</strong></a>). Vérifiez-le avec <code>hbmameui.exe</code>.</td></tr><tr><td>Le jeu ne démarre pas avec libretro: mame</td><td>Le jeu n'existe que dans HBMAME : utilisez hbmame.</td></tr><tr><td>Un hack n'apparaît pas dans la liste</td><td>Il est rangé dans le romset de son jeu parent : créez son fichier <code>.hb</code> (voir <a href="homebrew-mame.md#lancer-un-clone-dun-romset-merged"><strong>Guides</strong></a>).</td></tr><tr><td>Un jeu Neo Geo affiche une erreur de BIOS</td><td>Utilisez le <code>neogeo.zip</code> du romset HBMAME.</td></tr></tbody></table>
