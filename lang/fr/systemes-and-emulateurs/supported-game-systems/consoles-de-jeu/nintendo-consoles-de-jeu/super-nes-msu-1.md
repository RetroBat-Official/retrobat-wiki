---
description: Nintendo Hack
---

# Super NES MSU-1

<div align="left"><figure><img src="../../../../.gitbook/assets/image (876).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

Le **MSU-1** n'est pas une console mais une puce imaginaire, créée par byuu (Near), l'auteur de bsnes. Elle ajoute à la Super Nintendo ce que le projet de lecteur CD de Nintendo et Sony n'a jamais apporté : une bande-son de qualité CD et la lecture de vidéos ou de grandes quantités de données. Elle est prise en charge par les émulateurs et par les cartouches flash comme la SD2SNES (FXPAK Pro).

Elle est surtout utilisée par des hacks qui remplacent la musique de jeux connus par une version orchestrée ou celle d'une réédition : The Legend of Zelda: A Link to the Past, Super Metroid, Chrono Trigger, Final Fantasy VI, Super Mario World, Donkey Kong Country… Quelques créations originales l'utilisent aussi.

Les jeux se jouent comme des jeux Super Nintendo : les contrôles, les raccourcis et les options des émulateurs sont décrits sur la page [**Super Nintendo**](super-nintendo-entertainment-system-super-famicom.md).

{% embed url="https://fr.wikipedia.org/wiki/Super_Nintendo_CD-ROM_Adapter" %}

## En bref

<table><thead><tr><th width="287.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\snes-msu1</code></td></tr><tr><td><strong>Extensions</strong></td><td>.smc .sfc .squashfs</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: snes9x</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro ; Snes9x et Mesen par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores libretro, Snes9x (jeux référencés sur RetroAchievements)</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                     | Pour qui ?                   | Points forts                                                                  | Limites                                                                                                                          |
| ----------------------------- | ---------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **libretro: snes9x** (défaut) | Tout le monde                | Rapide et très compatible.                                                    | —                                                                                                                                |
| **libretro: mesen-s**         | Puristes                     | Émulation précise de Mesen-S.                                                 | Jeux à puce DSP : firmware nécessaire (voir la page [**Super Nintendo**](super-nintendo-entertainment-system-super-famicom.md)). |
| **libretro: bsnes**           | Puristes                     | Émulation très précise de bsnes, l'émulateur pour lequel le MSU-1 a été créé. | Plus gourmand que snes9x.                                                                                                        |
| **libretro: bsnes\_hd\_beta** | Amateurs de haute définition | Mode 7 en haute résolution.                                                   | Version bêta.                                                                                                                    |
| **mesen**                     | Utilisateurs de Mesen        | Mesen 2.                                                                      | Pas de RetroAchievements. Ne lit pas les `.squashfs`.                                                                            |
| **snes9x** (autonome)         | Utilisateurs de Snes9x       | Snes9x pour Windows, RetroAchievements.                                       | Ne lit pas les `.squashfs`.                                                                                                      |

**En cas de doute, gardez libretro: snes9x.**

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

Un jeu MSU-1 est composé de plusieurs fichiers qui portent le même nom :

<table><thead><tr><th width="246.5">Fichier</th><th>Description</th></tr></thead><tbody><tr><td><code>jeu.sfc</code> (ou <code>.smc</code>)</td><td>Le jeu, souvent un jeu Super Nintendo modifié par un patch.</td></tr><tr><td><code>jeu-1.pcm</code>, <code>jeu-2.pcm</code>…</td><td>Les musiques, une par piste.</td></tr><tr><td><code>jeu.msu</code></td><td>Les données (vidéos, images), pour les jeux qui en ont.</td></tr></tbody></table>

Rangez chaque jeu dans son propre dossier, avec tous ses fichiers :

```
roms\snes-msu1\Super Metroid MSU-1\Super Metroid.sfc
roms\snes-msu1\Super Metroid MSU-1\Super Metroid-1.pcm
roms\snes-msu1\Super Metroid MSU-1\Super Metroid-2.pcm
...
```

Le format **.squashfs** regroupe tous les fichiers d'un jeu en un seul : RetroBat l'ouvre pour les cores libretro. Il n'est pas lu par Mesen ni par Snes9x autonomes.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (877).png" alt=""><figcaption></figcaption></figure></div>

## Contrôles

RetroBat configure automatiquement les manettes. Les boutons, l'option **INVERSER LES BOUTONS A/B/X/Y**, le multitap et les raccourcis sont les mêmes que sur la page [**Super Nintendo**](super-nintendo-entertainment-system-super-famicom.md#controles).

## Dossiers

<table><thead><tr><th width="346.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Cores libretro, Snes9x, Mesen : sauvegardes des jeux</td><td><code>saves\snes-msu1</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><code>saves\snes-msu1\libretro.&#x3C;core></code> (ex. <code>saves\snes-msu1\libretro.snes9x</code>)</td></tr><tr><td>Snes9x : sauvegardes instantanées</td><td><code>saves\snes-msu1\snes9x\sstates</code></td></tr><tr><td>Mesen : sauvegardes instantanées</td><td><code>saves\snes-msu1\mesen\SaveStates</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots\snes9x</code>, <code>screenshots\mesen</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="289">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu démarre sans musique</td><td>Les fichiers <code>.pcm</code> doivent être dans le même dossier que le jeu et porter le même nom (<code>jeu-1.pcm</code>…).</td></tr><tr><td>Un <code>.squashfs</code> ne démarre pas</td><td>Utilisez un core libretro (Mesen et Snes9x autonomes ne le lisent pas).</td></tr></tbody></table>
