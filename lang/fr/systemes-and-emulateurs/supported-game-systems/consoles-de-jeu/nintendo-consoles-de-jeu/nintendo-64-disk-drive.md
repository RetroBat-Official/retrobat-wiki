---
description: Nintendo
---

# Nintendo 64 Disk Drive

<div align="left"><figure><img src="../../../../.gitbook/assets/image (850).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Présentation

Le **64DD** (Disk Drive) est un lecteur de disques magnétiques qui se branche sous la Nintendo 64. Il est sorti en décembre 1999, au Japon uniquement, avec le service en ligne Randnet, et a été arrêté en 2001. Il demande l'Expansion Pak.

Une dizaine de disques sont sortis : la série Mario Artist (Paint Studio, Talent Studio, Communication Kit, Polygon Studio), SimCity 64, Kyojin no Doshin et son extension, Japan Pro Golf Tour 64… Certains disques sont des extensions d'un jeu en cartouche, comme le **F-Zero X Expansion Kit**, qui ajoute un éditeur de circuits à F-Zero X.

Les jeux Nintendo 64 en cartouche se rangent dans `roms\n64`.

{% embed url="https://fr.wikipedia.org/wiki/Nintendo_64DD" %}

## En bref

<table><thead><tr><th width="272.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\n64dd</code></td></tr><tr><td><strong>Extensions</strong></td><td>.v64 .z64 .n64 .zip .7z .ndd</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>mupen64 (RMG)</td></tr><tr><td><strong>BIOS</strong></td><td><code>IPL_JAP.n64</code> obligatoire (<code>IPL_USA.n64</code> et <code>IPL_DEV.n64</code> optionnels)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, RMG ; Project64 et ares par raccourcis</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                       | Pour qui ?                | Points forts                                                            | Limites                                                                                                                                                                                       |
| ------------------------------- | ------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **mupen64** (RMG, défaut)       | Tout le monde             | Disques seuls et extensions de cartouche, IPL choisi d'après le disque. | —                                                                                                                                                                                             |
| **libretro: mupen64plus\_next** | Utilisateurs de RetroArch | Extensions de cartouche.                                                | Un disque seul demande une fausse cartouche (voir [**Jeux complets avec mupen64plus\_next**](nintendo-64-disk-drive.md#jeux-complets-avec-mupen64plus_next)). IPL à choisir dans les options. |
| **libretro: parallel\_n64**     | Utilisateurs de RetroArch | Disques seuls.                                                          | Pas d'extensions de cartouche.                                                                                                                                                                |
| **ares**                        | Puristes                  | Émulation très précise, disques seuls et extensions.                    | Sauvegardes instantanées par raccourcis.                                                                                                                                                      |
| **project64**                   | Utilisateurs de Project64 | Disques seuls et extensions.                                            | Sauvegardes instantanées par raccourcis.                                                                                                                                                      |

**En cas de doute, gardez mupen64 (RMG).**

## BIOS

Le 64DD démarre sur son propre programme, l'IPL. Tous les émulateurs en ont besoin.

<table><thead><tr><th width="132.75">Fichier</th><th width="215.25">Description</th><th width="165.5">Dossier</th><th>md5</th></tr></thead><tbody><tr><td><code>IPL_JAP.n64</code></td><td>IPL japonais : tous les disques du commerce</td><td><code>bios\Mupen64plus</code></td><td>8d3d9f294b6e174bc7b1d2fd1c727530</td></tr><tr><td><code>IPL_USA.n64</code></td><td>IPL américain (jamais commercialisé) : quelques prototypes</td><td><code>bios\Mupen64plus</code></td><td>37c36e4286d36892a9fc70eafe4104be</td></tr><tr><td><code>IPL_DEV.n64</code></td><td>IPL de développement : disques de développement</td><td><code>bios\Mupen64plus</code></td><td>aad37b1492886b892f1821f37fd3ae34</td></tr></tbody></table>

`IPL_JAP.n64` est obligatoire, les deux autres sont optionnels. Tous sont contrôlés par RetroBat.

RMG, Project64 et ares reçoivent les trois fichiers et choisissent l'IPL d'après le disque. Les cores libretro n'en lisent qu'un : RetroBat leur copie l'IPL japonais (`IPL.n64` pour mupen64plus\_next, `bios\64DD_IPL.bin` pour parallel\_n64). Pour un disque américain ou de développement, choisissez **ÉMULATION > BIOS > USA** ou **DEVKIT** dans les options du jeu.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (853).png" alt=""><figcaption></figcaption></figure></div>

## Quel format de jeu ?

<table><thead><tr><th width="220.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.ndd</strong></td><td>Image d'un disque 64DD.</td></tr><tr><td><strong>.z64</strong>, <strong>.v64</strong>, <strong>.n64</strong></td><td>Cartouche Nintendo 64 qui accompagne un disque d'extension (voir <a href="nintendo-64-disk-drive.md#lancer-un-jeu"><strong>Lancer un jeu</strong></a>).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr></tbody></table>

## Contrôles

Les contrôles sont ceux de la Nintendo 64 : voir la page [**Nintendo 64**](nintendo-64.md#controles), section **Contrôles**. Les mêmes dispositions et la reconnaissance des manettes N64 s'appliquent.

Raccourcis : voir la page [**Nintendo 64**](nintendo-64.md#raccourcis), section **Raccourcis** (RMG, Project64, ares ; raccourcis de RetroArch pour les cores libretro).

## Dossiers

| Contenu                                          | Dossier                                                                                    |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Cores libretro : sauvegardes des jeux            | `saves\n64dd`                                                                              |
| Cores libretro : sauvegardes instantanées        | `saves\n64dd\libretro.<core>`                                                              |
| RMG : sauvegardes des jeux                       | `saves\n64dd\sram`                                                                         |
| RMG : sauvegardes instantanées                   | `saves\n64dd\mupen64`                                                                      |
| Project64 : sauvegardes des jeux et instantanées | <p><code>saves\n64dd\project64</code></p><p><code>saves\n64dd\project64\sstates</code></p> |
| ares : sauvegardes des jeux et instantanées      | `saves\n64dd\ares`                                                                         |
| BIOS                                             | `bios\Mupen64plus`                                                                         |

## Guides

### Lancer un jeu

**Disque seul** (Mario Artist, SimCity 64…) : placez le `.ndd` dans `roms\n64dd` et lancez-le avec RMG, Project64, ares ou parallel\_n64.

**Disque d'extension** (F-Zero X Expansion Kit…) : il faut la cartouche et le disque, sous le même nom. Le disque garde l'extension de la cartouche, suivie de `.ndd` :

<table><thead><tr><th width="216.5">Fichier</th><th>Exemple</th></tr></thead><tbody><tr><td>Cartouche</td><td><code>F-Zero X - Expansion Kit (Japan).z64</code></td></tr><tr><td>Disque</td><td><code>F-Zero X - Expansion Kit (Japan).z64.ndd</code></td></tr></tbody></table>

Les deux fichiers apparaissent dans la liste : lancez l'un ou l'autre, RetroBat retrouve le second (RMG, Project64, ares, mupen64plus\_next). Avec ares, la cartouche peut aussi rester dans `roms\n64`, sous le même nom.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (852).png" alt=""><figcaption></figcaption></figure></div>

### Jeux complets avec mupen64plus\_next

mupen64plus\_next ne lance un disque qu'accompagné d'une cartouche. Pour un disque seul, ajoutez une fausse cartouche :

1. Renommez le disque avec une double extension : `SimCity 64 (Japan).ndd` devient `SimCity 64 (Japan).z64.ndd`.
2. Copiez n'importe quelle cartouche Nintendo 64 à côté et renommez-la `SimCity 64 (Japan).z64`.
3. Lancez le jeu.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (854).png" alt=""><figcaption></figcaption></figure></div>

Si c'est le jeu de la fausse cartouche qui démarre, le disque n'est pas reconnu : vérifiez l'IPL (voir [**BIOS**](nintendo-64-disk-drive.md#bios)) ou utilisez un autre dump du disque. Les autres émulateurs n'ont pas besoin de fausse cartouche.

## Problèmes connus

<table><thead><tr><th width="355.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas ou reste sur un écran noir</td><td>Vérifiez <code>IPL_JAP.n64</code> dans <code>bios\Mupen64plus</code> (voir <a href="nintendo-64-disk-drive.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>Un disque américain ou de développement ne démarre pas (cores libretro)</td><td>Choisissez l'IPL <strong>USA</strong> ou <strong>DEVKIT</strong> dans <strong>ÉMULATION > BIOS</strong>.</td></tr><tr><td>Le jeu de la cartouche démarre sans le disque</td><td>Vérifiez les noms des deux fichiers (voir <a href="nintendo-64-disk-drive.md#lancer-un-jeu"><strong>Lancer un jeu</strong></a>).</td></tr><tr><td>Un disque seul ne démarre pas avec mupen64plus_next</td><td>Voir <a href="nintendo-64-disk-drive.md#jeux-complets-avec-mupen64plus_next"><strong>Jeux complets avec mupen64plus_next</strong></a>, ou utilisez RMG.</td></tr><tr><td>Une extension ne démarre pas avec parallel_n64</td><td>parallel_n64 ne lit que les disques seuls : utilisez RMG.</td></tr></tbody></table>
