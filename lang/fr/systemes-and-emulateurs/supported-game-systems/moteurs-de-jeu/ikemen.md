---
description: Moteur de jeux de combat 2D compatible M.U.G.E.N
---

# IKEMEN

<div align="left"><figure><img src="../../../.gitbook/assets/image (820).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

**Ikemen GO** est un moteur libre de jeux de combat en 2D, compatible avec les personnages, décors et écrans de **M.U.G.E.N** (le célèbre moteur créé par Elecbyte en 1999). C'est la réécriture, en langage Go, d'un ancien moteur appelé simplement **Ikemen** (2016). Il ajoute de nombreuses fonctions : haute résolution, jeu en ligne, mode entraînement, scripts Lua…

La communauté crée avec Ikemen GO des jeux complets (personnages, décors, menus) : chaque jeu est livré dans un dossier avec son propre exécutable `Ikemen_GO.exe`. RetroBat lance cet exécutable et règle l'affichage du jeu.

{% embed url="https://ikemen-engine.github.io/" %}

## En bref

<table><thead><tr><th width="275.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\ikemen</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ikemen .game .pc .win</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>ikemen (moteur fourni avec chaque jeu)</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (réglages du jeu)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non (jeu en ligne intégré à Ikemen GO, non géré par RetroBat)</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="129.5">Émulateur</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>ikemen</strong> (seul émulateur)</td><td>Lance le moteur fourni avec le jeu. Plein écran, résolution du jeu, synchronisation verticale, anticrénelage et pilote vidéo réglés depuis RetroBat. Décorations.</td><td>Manettes à régler dans le jeu. Les options de RetroBat ne s'appliquent qu'après le premier lancement (voir <a href="ikemen.md#problemes-connus"><strong>Problèmes connus</strong></a>).</td></tr></tbody></table>

Les jeux faits pour **M.U.G.E.N** (avec `mugen.exe`) vont dans le système [**MUGEN**](mugen.md) (`roms\mugen`).

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="270.25">Format</th><th>Remarques</th></tr></thead><tbody><tr><td><strong>Dossier</strong> <code>.ikemen</code> (ou <code>.pc</code>, <code>.win</code>)</td><td>Le dossier du jeu, renommé avec l'extension. RetroBat lance l'exécutable (<code>.exe</code>) qu'il contient.</td></tr><tr><td><strong>.game</strong></td><td>Petit fichier texte dont la première ligne donne le chemin de l'exécutable du jeu : chemin complet, ou chemin relatif au dossier du fichier commençant par <code>.\</code> (ex. <code>.\Mon jeu\Ikemen_GO.exe</code>). Les lignes suivantes, facultatives, sont passées en arguments.</td></tr></tbody></table>

```
roms\
└─ ikemen\
   └─ Mon jeu.ikemen\
      ├─ Ikemen_GO.exe
      ├─ chars\
      ├─ data\
      ├─ save\
      │  └─ config.ini
      └─ stages\
```

Si le dossier contient plusieurs exécutables, RetroBat lance le premier (par ordre alphabétique, hors programmes de désinstallation) : utilisez un fichier `.game` pour choisir le bon.

<div align="left"><figure><img src="../../../.gitbook/assets/image (822).png" alt=""><figcaption></figcaption></figure></div>

## Contrôles

RetroBat ne configure pas les manettes : Ikemen GO utilise les réglages du jeu (fichier `save\config.ini`), modifiables dans le jeu (**Options > Input Settings > Joystick Config** dans le menu par défaut ; le nom change selon le jeu). Le joueur 1 utilise la première manette détectée par le jeu, le joueur 2 la deuxième : cet ordre peut différer de celui de RetroBat.

Boutons par défaut d'Ikemen GO (les jeux peuvent les changer) :

<table><thead><tr><th width="271.5">Manette RetroBat</th><th>Bouton du jeu</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Déplacement</td></tr><tr><td>SUD / EST</td><td>A / B (pieds)</td></tr><tr><td>OUEST / NORD</td><td>X / Y (poings)</td></tr><tr><td>R2 / R1</td><td>C / Z</td></tr><tr><td>L1 / L2</td><td>D / W</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Menu</td></tr></tbody></table>

Au clavier (joueur 1) : flèches, `Z` `X` `C` (A, B, C), `A` `S` `D` (X, Y, Z), `Q` `W` (D, W), `Entrée` (Start).

### Raccourcis

<table><thead><tr><th width="220">Raccourci</th><th width="187">Action</th><th>Clavier</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Quitter</td><td>—</td></tr><tr><td>—</td><td>Pause</td><td><code>Échap</code></td></tr><tr><td>—</td><td>Capture d'écran</td><td><code>F12</code></td></tr><tr><td>—</td><td>Plein écran / fenêtre</td><td><code>Alt</code> + <code>Entrée</code></td></tr></tbody></table>

## Dossiers

<table><thead><tr><th width="320.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\ikemen</code></td></tr><tr><td>Réglages du jeu (affichage, touches, options)</td><td><p><code>roms\ikemen\&#x3C;jeu>\save\config.ini</code></p><p>(<code>config.json</code> pour les anciennes versions)</p></td></tr><tr><td>Sauvegardes du jeu (statistiques, scores)</td><td><code>roms\ikemen\&#x3C;jeu>\save</code></td></tr><tr><td>Captures d'écran (<code>F12</code>)</td><td>dossier du jeu (réglage <code>ScreenshotFolder</code> de <code>config.ini</code>)</td></tr></tbody></table>

## Options utiles

RetroBat modifie les réglages déjà présents dans le fichier de configuration du jeu : une option sans équivalent dans la version d'Ikemen GO du jeu n'a pas d'effet.

| Option                                  | Effet                                                                                                                              |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **RÉSOLUTION INTERNE**                  | Résolution native du jeu (de 320x240 à 1920x1080, ou **IDENTIQUE À L'ÉCRAN**). Sans réglage, celle choisie par le jeu.             |
| **SYNCHRONISATION VERTICALE**           | Évite les déchirures de l'image (activée par défaut).                                                                              |
| **RENDU VISUEL > ANTICRÉNELAGE (MSAA)** | Adoucit les contours : **2X** à **32X** (désactivé par défaut). Plus la valeur est élevée, plus la carte graphique est sollicitée. |
| **PILOTES > VIDÉO**                     | **OPENGL** (défaut) ou **VULKAN**. Uniquement pour les versions récentes d'Ikemen GO. Vulkan est expérimental.                     |
| **VIDÉO > INDEX DE L'ÉCRAN**            | Écran utilisé pour le jeu.                                                                                                         |
| **DÉCORATIONS**                         | Habillage autour de l'image (voir la page Décorations).                                                                            |

Le jeu est lancé en plein écran sans bordure ; **PRÉFÉRER LE PLEIN ÉCRAN EXCLUSIF** le passe en plein écran exclusif, sauf quand une décoration est affichée par la fenêtre par-dessus le jeu (quand ReShade n'est pas utilisé).

## Problèmes connus

| Problème                                               | Solution                                                                                                                                                   |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Le premier lancement se fait en fenêtre                | Le jeu crée son fichier `save\config.ini` au premier lancement : RetroBat applique ses réglages à partir du lancement suivant. Quittez et relancez le jeu. |
| **PILOTES > VIDÉO** sans effet                         | Le jeu utilise une ancienne version d'Ikemen GO, qui n'a pas le choix du pilote.                                                                           |
| Le mauvais programme se lance                          | Le dossier contient plusieurs exécutables : créez un fichier `.game` qui pointe vers `Ikemen_GO.exe`.                                                      |
| Les manettes sont inversées ou un bouton ne répond pas | Réglez les manettes dans les options du jeu (**Joystick Config**).                                                                                         |
| Écran noir ou plantage en VULKAN                       | Repassez **PILOTES > VIDÉO** sur **OPENGL**.                                                                                                               |
