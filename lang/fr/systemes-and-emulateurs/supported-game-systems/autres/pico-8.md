---
description: Lexaloffle Games
---

# Pico-8

<div align="left"><figure><img src="../../../.gitbook/assets/image (950).png" alt="" width="373"><figcaption></figcaption></figure></div>

## Présentation

**PICO-8** est une console imaginaire (« fantasy console ») créée par Lexaloffle en 2015. Elle impose des limites volontaires : écran de 128 × 128 pixels, 16 couleurs, deux boutons d'action (**O** et **X**), cartouches de 32 Ko. Les jeux, souvent très soignés (Celeste est né sur PICO-8), sont écrits en Lua et partagés gratuitement par la communauté.

Les cartouches sont des fichiers `.p8`, ou des images `.p8.png` qui montrent l'étiquette du jeu et contiennent le jeu.

{% embed url="https://fr.wikipedia.org/wiki/Pico-8" %}

{% embed url="https://www.lexaloffle.com/pico-8.php" %}

## En bref

<table><thead><tr><th width="294"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\pico8</code></td></tr><tr><td><strong>Extensions</strong></td><td>.p8 .png .exe</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: retro8</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (cores libretro) ; PICO-8 gère ses manettes lui-même</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: fake08</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="131.5">Émulateur</th><th width="148">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: retro8</strong> (défaut)</td><td>Jeux simples</td><td>Fourni avec RetroBat.</td><td>Émulateur en développement : une partie des jeux ne marche pas. Pas de sauvegarde des jeux, pas de sauvegarde instantanée, pas de menu pause. Boutons O et X inversés par rapport aux autres émulateurs.</td></tr><tr><td><strong>libretro: fake08</strong></td><td>Tout le monde</td><td>Fourni avec RetroBat. Bonne compatibilité, sauvegardes des jeux et sauvegardes instantanées, menu pause.</td><td>Quelques jeux récents ne marchent pas.</td></tr><tr><td><strong>pico8</strong></td><td>Possesseurs de PICO-8</td><td>Le vrai PICO-8 : tous les jeux marchent, jeux exportés en <code>.exe</code>.</td><td>Payant, <strong>pas fourni</strong> avec RetroBat.</td></tr></tbody></table>

**Conseil : choisissez libretro: fake08** pour le système, et **pico8** si vous avez acheté PICO-8.

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="117">Format</th><th width="125">Émulateurs</th><th>Description</th></tr></thead><tbody><tr><td><strong>.p8</strong></td><td>Tous</td><td>Cartouche au format texte.</td></tr><tr><td><strong>.p8.png</strong></td><td>Tous</td><td>Cartouche en image : l'étiquette du jeu, avec le jeu caché dedans. Ne la convertissez pas, gardez le <code>.png</code> tel quel.</td></tr><tr><td><strong>.exe</strong></td><td>pico8</td><td>Jeu exporté par PICO-8 pour Windows.</td></tr></tbody></table>

Les jeux se trouvent sur le site de Lexaloffle (rubrique **BBS**) et sur itch.io.

## Contrôles

RetroBat configure automatiquement la manette pour les cores libretro. PICO-8 lit les manettes lui-même.

| Manette RetroBat     | libretro: fake08                           | pico8      | libretro: retro8 |
| -------------------- | ------------------------------------------ | ---------- | ---------------- |
| Croix directionnelle | Croix                                      | Croix      | Croix            |
| SUD                  | O                                          | O          | X                |
| EST                  | X                                          | X          | O                |
| START                | Menu pause                                 | Menu pause | —                |
| NORD                 | Clic souris (jeux qui utilisent la souris) | —          | —                |

Avec **pico8**, si une manette n'est pas reconnue, ajoutez sa configuration SDL dans `sdl_controllers.txt` (dossier `emulators\pico8`).

### Raccourcis

<table><thead><tr><th width="179">Émulateur</th><th>Raccourcis</th></tr></thead><tbody><tr><td>Cores libretro</td><td>Raccourcis standards de RetroArch (voir la page <a href="../../../navigation/hotkeys.md"><strong>Raccourcis</strong></a>).</td></tr><tr><td>pico8</td><td><strong>HOTKEY + START</strong> : quitter.</td></tr></tbody></table>

## Installer PICO-8 (émulateur pico8)

1. Achetez PICO-8 sur le site de Lexaloffle et téléchargez la version **Windows** (`.zip`).
2. Copiez le contenu du `.zip` (`pico8.exe`, `pico8.dat`, `SDL2.dll`…) dans `emulators\pico8`.
3. Choisissez l'émulateur **pico8** pour le système ou pour un jeu.

## Options utiles

Avec **pico8**, dans les options avancées du système ou du jeu :

* **VIDÉO > RÉSOLUTION DE L'ÉCRAN**, **FORCER PLEIN ÉCRAN**, **INDEX DE L'ÉCRAN**.

## Dossiers

| Contenu                                        | Dossier                       |
| ---------------------------------------------- | ----------------------------- |
| fake08 : sauvegardes des jeux                  | `saves\pico8\cdata`           |
| fake08 : sauvegardes instantanées              | `saves\pico8\libretro.fake08` |
| pico8 : réglages et sauvegardes des jeux       | `emulators\pico8` (`cdata`)   |
| pico8 : captures d'écran (F6) et GIF (F8 / F9) | `screenshots\pico8`           |
| Cores libretro : captures d'écran              | `screenshots`                 |

## Problèmes connus

<table><thead><tr><th width="319">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Un jeu ne démarre pas ou plante avec libretro: retro8</td><td>retro8 ne gère pas tout PICO-8 : choisissez <strong>libretro: fake08</strong> (ou <strong>pico8</strong>).</td></tr><tr><td>Les boutons O et X sont inversés</td><td>C'est le cas avec retro8 : choisissez <strong>libretro: fake08</strong>.</td></tr><tr><td>La progression n'est pas gardée</td><td>retro8 ne garde pas les sauvegardes des jeux : choisissez <strong>libretro: fake08</strong> ou <strong>pico8</strong>.</td></tr><tr><td>Retour immédiat à la liste avec pico8</td><td>PICO-8 n'est pas installé : copiez <code>pico8.exe</code> et ses fichiers dans <code>emulators\pico8</code> (voir <a href="pico-8.md#installer-pico-8-emulateur-pico8">Installer PICO-8</a>).</td></tr><tr><td>Un jeu <code>.exe</code> ne démarre pas</td><td>Les cores libretro ne lisent pas les <code>.exe</code> : choisissez l'émulateur <strong>pico8</strong> pour ce jeu (PICO-8 doit aussi être installé).</td></tr><tr><td>HOTKEY + START ne ferme pas un jeu <code>.exe</code></td><td>Utilisez le menu pause du jeu, ou <strong>ALT + F4</strong> au clavier.</td></tr></tbody></table>
