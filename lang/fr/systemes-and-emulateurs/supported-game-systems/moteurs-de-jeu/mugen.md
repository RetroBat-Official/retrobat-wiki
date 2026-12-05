---
description: Moteur de jeux de combat 2D - Créé en 1999
---

# MUGEN

<div align="left"><figure><img src="../../../.gitbook/assets/image (847).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

**M.U.G.E.N** est un moteur de jeux de combat en 2D créé par **Elecbyte** en 1999. Gratuit, il permet de créer ses propres personnages, décors, écrans de menu (« screenpacks ») et musiques : la communauté en a produit des dizaines de milliers, souvent inspirés de Street Fighter, The King of Fighters ou Marvel vs. Capcom.

Les jeux MUGEN sont distribués dans un dossier complet avec le moteur (`mugen.exe`), les personnages et les décors. RetroBat lance ce moteur et règle l'affichage du jeu.

{% embed url="https://fr.wikipedia.org/wiki/MUGEN_(moteur_de_jeu)" %}

## En bref

<table><thead><tr><th width="281.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\mugen</code></td></tr><tr><td><strong>Extensions</strong></td><td>.mugen .game .pc .win</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>mugen (moteur fourni avec chaque jeu)</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Partielle (manette activée, boutons réglés dans le jeu)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="213.25">Émulateur</th><th width="315.75">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>mugen</strong> (seul émulateur)</td><td>Lance le moteur fourni avec le jeu, en plein écran, avec la résolution du jeu et la synchronisation verticale réglées depuis RetroBat. Active la manette.</td><td>Boutons à régler dans le jeu. Pas de décorations.</td></tr></tbody></table>

Les jeux faits pour **Ikemen GO** (avec `Ikemen_GO.exe`) vont dans le système [**IKEMEN**](ikemen.md) (`roms\ikemen`).

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="167.75">Format</th><th>Remarques</th></tr></thead><tbody><tr><td><strong>Dossier</strong> <code>.mugen</code> (ou <code>.pc</code>, <code>.win</code>)</td><td>Le dossier du jeu, renommé avec l'extension. RetroBat lance l'exécutable (<code>.exe</code>) qu'il contient.</td></tr><tr><td><strong>.game</strong></td><td>Petit fichier texte dont la première ligne donne le chemin de l'exécutable du jeu : chemin complet, ou chemin relatif au dossier du fichier commençant par <code>.\</code> (ex. <code>.\Mon jeu\mugen.exe</code>). Les lignes suivantes, facultatives, sont passées en arguments.</td></tr></tbody></table>

```
roms\
└─ mugen\
   └─ Mon jeu.mugen\
      ├─ mugen.exe
      ├─ chars\
      ├─ data\
      │  └─ mugen.cfg
      ├─ sound\
      └─ stages\
```

Si le dossier contient plusieurs exécutables, RetroBat lance le premier (par ordre alphabétique, hors programmes de désinstallation) : utilisez un fichier `.game` pour choisir le bon.

<div align="left"><figure><img src="../../../.gitbook/assets/image (849).png" alt=""><figcaption></figcaption></figure></div>

## Contrôles

Quand une manette est branchée, RetroBat active la manette des joueurs 1 et 2 dans `data\mugen.cfg` (`P1.Joystick.type` et `P2.Joystick.type` de la section `[Input]`, présents dans MUGEN 1.0 et 1.1). Les boutons et l'ordre des manettes restent ceux du jeu : changez-les dans les options du jeu (**Input Config**).

Boutons habituels de MUGEN avec une manette type Xbox (les jeux peuvent les changer) :

<table><thead><tr><th width="265.25">Manette RetroBat</th><th>Bouton du jeu</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Déplacement</td></tr><tr><td>SUD / EST</td><td>A / B (pieds)</td></tr><tr><td>OUEST / NORD</td><td>X / Y (poings)</td></tr><tr><td>L1</td><td>Z</td></tr><tr><td>R1</td><td>C</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

### Raccourcis

<table><thead><tr><th width="178.25">Raccourci</th><th width="239">Action</th><th>Clavier</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Quitter</td><td>—</td></tr><tr><td>—</td><td>Capture d'écran (PNG)</td><td><code>F12</code></td></tr><tr><td>—</td><td>Plein écran / fenêtre</td><td><code>Alt</code> + <code>Entrée</code></td></tr></tbody></table>

Les touches `F1` à `F5` sont des touches de débogage de MUGEN (désactivables avec `AllowDebugKeys = 0` dans `data\mugen.cfg`).

## Dossiers

| Contenu                                       | Dossier                           |
| --------------------------------------------- | --------------------------------- |
| Jeux                                          | `roms\mugen`                      |
| Réglages du jeu (affichage, touches, options) | `roms\mugen\<jeu>\data\mugen.cfg` |

## Options utiles

<table><thead><tr><th width="309">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>RÉSOLUTION INTERNE</strong></td><td>Résolution native du jeu (640x480, 960x720, 1280x720, 1280x960, 1920x1080 ou <strong>IDENTIQUE À L'ÉCRAN</strong>). Sans réglage, celle réglée dans le jeu.</td></tr><tr><td><strong>VIDÉO > RÉSOLUTION DE L'ÉCRAN</strong></td><td>Change la résolution de l'écran pendant le jeu ; c'est aussi la taille de la fenêtre du jeu. Sans réglage, la résolution actuelle de l'écran.</td></tr><tr><td><strong>SYNCHRONISATION VERTICALE</strong></td><td>Évite les déchirures de l'image (activée par défaut).</td></tr><tr><td><strong>VIDÉO > INDEX DE L'ÉCRAN</strong></td><td>Écran utilisé pour le jeu.</td></tr></tbody></table>

Dans `data\mugen.cfg`, RetroBat écrit la résolution de l'écran comme taille de la fenêtre (`Width` / `Height`), et la **RÉSOLUTION INTERNE**, si elle est réglée, comme résolution du jeu (`GameWidth` / `GameHeight`, MUGEN 1.0 et 1.1). Les screenpacks sont faits pour une résolution donnée (souvent 640x480 ou 1280x720) : en changer peut décaler les menus.

<div align="left"><figure><img src="../../../.gitbook/assets/image (848).png" alt=""><figcaption></figcaption></figure></div>

## Problèmes connus

<table><thead><tr><th width="281.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Les options de RetroBat n'ont pas d'effet</td><td>Le jeu n'a pas de fichier <code>data\mugen.cfg</code> : RetroBat ne modifie que ce fichier.</td></tr><tr><td>La manette ne répond pas</td><td>Branchez-la avant de lancer le jeu. Avec une version ancienne de MUGEN (sans <code>P1.Joystick.type</code> dans <code>data\mugen.cfg</code>), activez-la dans les options du jeu (<strong>Input Config</strong>).</td></tr><tr><td>Menus ou décors mal cadrés, coupés ou étirés</td><td>La <strong>RÉSOLUTION INTERNE</strong> ne correspond pas à celle du screenpack : remettez-la par défaut (résolution réglée dans le jeu) ou choisissez celle du screenpack (souvent 640x480 ou 1280x720). Avec MUGEN 1.1, les réglages <code>KeepAspect</code>, <code>StageFit</code> et <code>SystemFit</code> de la section <code>[Video]</code> de <code>data\mugen.cfg</code> changent aussi le cadrage.</td></tr><tr><td>Le mauvais programme se lance</td><td>Le dossier contient plusieurs exécutables : créez un fichier <code>.game</code> qui pointe vers <code>mugen.exe</code>.</td></tr><tr><td>Le jeu est lent</td><td>Avec MUGEN 1.1, réglez <code>RenderMode = OpenGL</code> dans la section <code>[Video]</code> de <code>data\mugen.cfg</code>.</td></tr></tbody></table>
