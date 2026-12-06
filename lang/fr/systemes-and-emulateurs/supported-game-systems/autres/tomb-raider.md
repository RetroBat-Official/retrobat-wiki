---
description: OpenLara
---

# Tomb Raider

<div align="left"><figure><img src="../../../.gitbook/assets/image (864).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

**Tomb Raider** (Core Design, 1996) est le premier jeu de la série de Lara Croft, un jeu d'action et d'aventure en 3D.

RetroBat le lance avec le core libretro **OpenLara**, un moteur libre qui reprend le jeu d'origine en haute résolution.

Les fichiers du jeu ne sont pas fournis : utilisez ceux de votre propre exemplaire (PC, PlayStation, Saturn, ou Steam / GOG).

{% embed url="https://docs.libretro.com/library/openlara/" %}

## En bref

<table><thead><tr><th width="282.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\openlara</code></td></tr><tr><td><strong>Extensions</strong></td><td>.croft</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: openlara</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (fichiers du jeu à fournir)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non : sauvegardes du jeu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr><tr><td><strong>Pistolets</strong></td><td>—</td></tr><tr><td><strong>Volants</strong></td><td>—</td></tr><tr><td><strong>BIOS optionnels</strong></td><td>—</td></tr></tbody></table>

{% hint style="info" %}
Seul Tomb Raider 1 est jouable du début à la fin avec OpenLara.
{% endhint %}

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

Un fichier texte `.croft` placé dans `roms\openlara` indique le niveau à lancer. Le core accepte les niveaux `.phd` (PC), `.psx` (PlayStation), `.sat` (Saturn) et `.tr2`.

Par exemple, ce fichier lance le niveau « gym » (le manoir de Lara) de Tomb Raider 1 :

<div align="left"><figure><img src="../../../.gitbook/assets/image (865).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="info" %}
Une fois un niveau lancé, le menu du jeu permet de démarrer une partie.
{% endhint %}

## Contrôles

### Configuration automatique

<table><thead><tr><th width="217.75">Manette RetroBat</th><th>Action</th></tr></thead><tbody><tr><td>Croix</td><td>Se déplacer</td></tr><tr><td>OUEST</td><td>Sauter</td></tr><tr><td>SUD</td><td>Action (tirer, attraper)</td></tr><tr><td>EST</td><td>Roulade</td></tr><tr><td>NORD</td><td>Sortir l'arme</td></tr><tr><td>L1</td><td>Regarder (maintenu)</td></tr><tr><td>R1</td><td>Marcher (maintenu)</td></tr><tr><td>L2</td><td>S'accroupir (Tomb Raider 3 et plus)</td></tr><tr><td>R2</td><td>Sprint (Tomb Raider 3 et plus)</td></tr><tr><td>SELECT</td><td>Inventaire</td></tr><tr><td>START</td><td>Menu</td></tr></tbody></table>

### Raccourcis

Raccourcis de RetroArch, sans sauvegardes instantanées. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="287.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux et fichiers <code>.croft</code></td><td><code>roms\openlara</code></td></tr></tbody></table>

## Guides

### Organisation des fichiers

```
roms\openlara\
├── *.croft
└── Tomb Raider\
    ├── audio\
    │   ├── 1\   (XXX.ogg ou track_XX.ogg)
    │   ├── 2\   (track_XX.ogg et MAIN.SFX)
    │   └── 3\   (track_XX.ogg et MAIN.SFX)
    ├── level\
    │   ├── 1\   (*.PNG et *.PHD, *.PSX ou *.SAT)
    │   ├── 2\   (*.PNG et *.TR2 ou *.PSX)
    │   └── 3\   (*.PNG et *.TR2 ou *.PSX)
    └── video\
        ├── 1\   (*.RPL ou *.FMV)
        ├── 2\   (*.RPL ou *.FMV)
        └── 3\   (*.RPL ou *.FMV)
```

### Options

**RÉSOLUTION INTERNE** de 320x240 à 7680x4320, **VIDÉO > FRAMERATE** de 30 à 244 images par seconde.
