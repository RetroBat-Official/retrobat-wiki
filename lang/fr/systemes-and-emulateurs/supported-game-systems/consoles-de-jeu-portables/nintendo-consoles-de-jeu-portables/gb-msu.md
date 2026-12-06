---
description: Nintendo Hack
---

# Game Boy MSU

## Présentation

Le système **Game Boy MSU** regroupe les hacks de jeux Game Boy qui utilisent le **MSU-1** à travers le Super Game Boy. Le MSU-1 est une puce imaginaire créée par byuu (Near), l'auteur de bsnes, qui ajoute à la Super Nintendo une bande-son de qualité CD (voir la page [**Super NES MSU-1**](../../consoles-de-jeu/nintendo-consoles-de-jeu/super-nes-msu-1.md)). Comme le Super Game Boy est une cartouche Super Nintendo, un hack peut modifier son programme pour remplacer la musique d'un jeu Game Boy (par exemple The Legend of Zelda: Link's Awakening).

Ces jeux se lancent avec bsnes, qui émule la Super Nintendo et le Super Game Boy. Les boutons sont ceux de la page [**Super Game Boy**](../../consoles-de-jeu/nintendo-consoles-de-jeu/super-game-boy.md).

## En bref

<table><thead><tr><th width="276.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\sgb-msu1</code></td></tr><tr><td><strong>Extensions</strong></td><td>.gb .gbc .squashfs</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: bsnes</td></tr><tr><td><strong>BIOS</strong></td><td><code>.sfc</code> du Super Game Boy (modifié par le hack) à côté de chaque jeu</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores libretro (jeux référencés sur RetroAchievements)</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="161.5">Émulateur</th><th width="136.75">Pour qui ?</th><th width="304">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: bsnes</strong> (défaut)</td><td>Tout le monde</td><td>Émulation très précise de bsnes, l'émulateur pour lequel le MSU-1 a été créé.</td><td>—</td></tr><tr><td><strong>libretro: bsnes_hd_beta</strong></td><td>Curieux</td><td>bsnes avec les options haute définition (utiles seulement en mode 7, absent des jeux Game Boy).</td><td>Version bêta.</td></tr></tbody></table>

**En cas de doute, gardez libretro: bsnes.**

## BIOS

Il n'y a pas de BIOS à placer dans `bios` : chaque jeu a besoin du programme du Super Game Boy, **fourni modifié par le hack** (`.sfc`). bsnes le cherche à côté du jeu, sous le même nom. C'est ce programme modifié qui lit les musiques.

Sans ce fichier, bsnes utilise `SGB1.sfc` ou `SGB2.sfc` du dossier `bios` (voir la page [**Super Game Boy**](../../consoles-de-jeu/nintendo-consoles-de-jeu/super-game-boy.md)) : le jeu démarre sans la musique MSU-1.

## Quel format de jeu ?

Un jeu Game Boy MSU est composé de plusieurs fichiers qui portent le même nom :

<table><thead><tr><th width="226.5">Fichier</th><th>Description</th></tr></thead><tbody><tr><td><code>jeu.gb</code> (ou <code>.gbc</code>)</td><td>Le jeu Game Boy, parfois modifié par le hack.</td></tr><tr><td><code>jeu.sfc</code></td><td>Le programme du Super Game Boy modifié par le hack, renommé comme le jeu.</td></tr><tr><td><code>jeu-1.pcm</code>, <code>jeu-2.pcm</code>…</td><td>Les musiques, une par piste.</td></tr><tr><td><code>jeu.msu</code></td><td>Les données du MSU-1, pour les hacks qui en ont.</td></tr></tbody></table>

Rangez chaque jeu dans son propre dossier, avec tous ses fichiers :

```
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening.gb
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening.sfc
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening.msu
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening-1.pcm
...
```

Le format **.squashfs** regroupe tous les fichiers d'un jeu en un seul : RetroBat l'ouvre avant de lancer le jeu.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (875).png" alt=""><figcaption></figcaption></figure></div>

## Contrôles

RetroBat configure automatiquement les manettes. Les boutons (SUD = B, EST = A, SELECT, START) et les options **INVERSER LES BOUTONS A/B/X/Y** et **REMAPPER SELECT SUR** sont ceux de la page [**Game Boy**](game-boy.md#controles). Les raccourcis sont ceux de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

<div align="left"><figure><img src="../../../../.gitbook/assets/image (874).png" alt="" width="338"><figcaption></figcaption></figure></div>

## Dossiers

<table><thead><tr><th width="310.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes des jeux</td><td><code>saves\sgb-msu1</code></td></tr><tr><td>Sauvegardes instantanées</td><td><code>saves\sgb-msu1\libretro.&#x3C;core></code> (ex. <code>saves\sgb-msu1\libretro.bsnes</code>)</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="329">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu démarre sans la musique MSU-1</td><td>Le <code>.sfc</code> du hack doit être à côté du jeu et porter son nom (<code>jeu.sfc</code>). Les <code>.pcm</code> doivent s'appeler <code>jeu-1.pcm</code>, <code>jeu-2.pcm</code>…</td></tr><tr><td>Le jeu ne démarre pas</td><td>Il manque le <code>.sfc</code> du hack, et <code>SGB1.sfc</code> / <code>SGB2.sfc</code> sont absents de <code>bios</code>.</td></tr><tr><td>Un jeu Game Boy sans MSU-1</td><td>Rangez-le dans <code>roms\sgb</code> (Super Game Boy) ou <code>roms\gb</code>.</td></tr></tbody></table>
