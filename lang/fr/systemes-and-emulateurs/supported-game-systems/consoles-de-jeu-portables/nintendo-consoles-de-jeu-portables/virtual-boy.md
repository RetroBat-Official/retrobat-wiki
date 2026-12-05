---
description: Nintendo
---

# Virtual Boy

<div align="left"><figure><img src="../../../../.gitbook/assets/image (845).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Présentation

Le **Virtual Boy** est une console de Nintendo, sortie en 1995 et conçue par Gunpei Yokoi, le créateur du Game Boy. Posée sur un pied, elle se regarde comme une paire de jumelles : deux écrans rouges, un pour chaque œil, donnent un vrai relief en 3D. Sa manette a deux croix directionnelles, une de chaque côté.

Vendue cher, inconfortable et limitée au rouge et noir, elle est arrêtée en 1996, après 22 jeux : Mario's Tennis, Virtual Boy Wario Land, Red Alarm, Teleroboxer, Galactic Pinball, Mario Clash, Jack Bros., Vertical Force, 3D Tetris, Virtual Fishing…

{% embed url="https://fr.wikipedia.org/wiki/Virtual_Boy" %}

## En bref

<table><thead><tr><th width="301.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\virtualboy</code></td></tr><tr><td><strong>Extensions</strong></td><td>.vb .vboy .bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mednafen_vb</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro ; BizHawk par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="214.5">Émulateur</th><th width="323.5">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mednafen_vb</strong> (défaut)</td><td>Émulation de Mednafen, très fidèle. Relief 3D (lunettes anaglyphes, côte à côte), palettes, retour arrière, RetroAchievements, jeu en réseau.</td><td>—</td></tr><tr><td><strong>bizhawk</strong> (VirtualBoyee)</td><td>Même émulation (Mednafen), dans BizHawk.</td><td>Pas d'option de 3D ni de palette dans RetroBat.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mednafen\_vb.**

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

Les jeux sont des fichiers `.vb` (ou `.vboy`, `.bin`), qui peuvent être compressés en `.zip` ou `.7z`.

## Contrôles

RetroBat configure automatiquement la manette pour les deux émulateurs.

<table><thead><tr><th width="295.25">Manette RetroBat</th><th>Virtual Boy</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix gauche</td></tr><tr><td>Stick droit</td><td>Croix droite</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>L1</td><td>L</td></tr><tr><td>R1</td><td>R</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>START</td></tr></tbody></table>

* **Core mednafen\_vb** : la croix droite est aussi sur **L2** (haut), **R2** (gauche), **L3** (bas) et **R3** (droite). **CONTRÔLES > STICK DROIT COMME CROIX DROITE** (activé par défaut) la met sur le stick droit. **NORD** allume le témoin de piles faibles, sans effet sur le jeu.
* **BizHawk** : même disposition.

La croix droite sert dans peu de jeux (Red Alarm, Teleroboxer, 3D Tetris…), le plus souvent pour orienter la vue ou le second bras.

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. BizHawk utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                      | Dossier                                                   |
| -------------------------------------------- | --------------------------------------------------------- |
| Jeux                                         | `roms\virtualboy`                                         |
| Core mednafen\_vb : sauvegardes des jeux     | `saves\virtualboy`                                        |
| Core mednafen\_vb : sauvegardes instantanées | `saves\virtualboy\libretro.mednafen_vb`                   |
| BizHawk : sauvegardes des jeux               | `saves\virtualboy\bizhawk`                                |
| BizHawk : sauvegardes instantanées           | `saves\virtualboy\bizhawk\sstates\VirtualBoyee`           |
| Captures d'écran                             | `screenshots`, `screenshots\bizhawk\virtualboy` (BizHawk) |

## Guides

### Jouer en 3D

Par défaut, le jeu s'affiche en 2D : seule l'image de l'œil gauche est montrée, en rouge et noir. Avec le core mednafen\_vb, **RENDU VISUEL > ACTIVER LA 3D** affiche le relief :

<table><thead><tr><th width="276.5">Choix</th><th>Pour quoi ?</th></tr></thead><tbody><tr><td><strong>NON</strong> (défaut)</td><td>Écran normal, en 2D.</td></tr><tr><td><strong>ANAGLYPHE ROUGE BLEU</strong>, <strong>ANAGLYPHE ROUGE CYAN</strong></td><td>Lunettes 3D en carton ou en plastique, aux verres de ces couleurs. Choisissez les couleurs de vos lunettes.</td></tr><tr><td><strong>CÔTE À CÔTE</strong></td><td>Casque de réalité virtuelle, téléviseur ou écran 3D en mode côte à côte. L'image de chaque œil est affichée l'une à côté de l'autre.</td></tr></tbody></table>

### Changer les couleurs

Le rouge et noir peut fatiguer les yeux. Avec le core mednafen\_vb, **RENDU VISUEL > PALETTE** remplace le rouge par une autre couleur (blanc, bleu, cyan, vert, magenta, jaune). En mode anaglyphe, les couleurs sont celles des lunettes.

## Problèmes connus

<table><thead><tr><th width="280.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>L'image est rouge et noire</td><td>C'est normal : la console n'affichait que du rouge. Voir <a href="virtual-boy.md#changer-les-couleurs"><strong>Changer les couleurs</strong></a>.</td></tr><tr><td>L'image est en double ou floue</td><td><strong>ACTIVER LA 3D</strong> est réglé sur un mode 3D : choisissez <strong>NON</strong>, ou les couleurs de vos lunettes.</td></tr><tr><td>La croix droite ne répond pas</td><td>Avec le core mednafen_vb, activez <strong>STICK DROIT COMME CROIX DROITE</strong>, ou utilisez L2, R2, L3 et R3.</td></tr></tbody></table>
