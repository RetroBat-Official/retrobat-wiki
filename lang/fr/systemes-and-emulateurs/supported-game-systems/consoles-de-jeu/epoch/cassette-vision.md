---
description: Epoch Co.
---

# Cassette Vision

<div align="left"><figure><img src="../../../../.gitbook/assets/image (893).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

La **Cassette Vision** (Epoch, 1981) est une console sortie uniquement au Japon, où elle a été la plus vendue avant l'arrivée de la Famicom. Les manettes sont intégrées à la console : deux paires de molettes et des boutons. Le processeur NEC µPD777 se trouve dans chaque cartouche et non dans la console. Une dizaine de jeux sont sortis (Galaxian, Battle Vader, New Baseball, Big Sports 12…).

{% embed url="https://fr.wikipedia.org/wiki/Epoch_Cassette_Vision" %}

## En bref

<table><thead><tr><th width="289"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\cassettevision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin777 .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: pd777</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                    | Pour qui ?    | Points forts                  | Limites                          |
| ---------------------------- | ------------- | ----------------------------- | -------------------------------- |
| **libretro: pd777** (défaut) | Tout le monde | Seul émulateur de la console. | Pas de sauvegardes instantanées. |

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

Un jeu Cassette Vision se compose de deux fichiers : le programme (`.bin777`) et les graphismes (`.ptn777`).

<table><thead><tr><th width="156.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong></td><td>Archive contenant le <code>.bin777</code> et le <code>.ptn777</code> du jeu. Format à privilégier.</td></tr><tr><td><strong>.bin777</strong></td><td>Programme du jeu. Le <code>.ptn777</code> du même nom doit se trouver dans le même dossier.</td></tr></tbody></table>

Si le jeu ne peut pas être chargé, le core lance une démo intégrée (des ballons).

## Contrôles

RetroBat configure automatiquement les manettes. La croix et les boutons de chaque manette agissent sur les commandes de la console ; le stick gauche remplace les molettes.

<table><thead><tr><th width="325.25">Manette RetroBat</th><th>Cassette Vision</th></tr></thead><tbody><tr><td>Croix Gauche / Droite</td><td>Levier (levier 1 pour la manette 1, levier 2 pour la manette 2)</td></tr><tr><td>Croix Haut / Bas</td><td>Sélecteur de parcours (+ / −)</td></tr><tr><td>Stick gauche (axe vertical / horizontal)</td><td>Molettes 1 et 2 (manette 1), 3 et 4 (manette 2)</td></tr><tr><td>NORD</td><td>Push 1</td></tr><tr><td>SUD</td><td>Push 2</td></tr><tr><td>OUEST</td><td>Push 3</td></tr><tr><td>EST</td><td>Push 4</td></tr><tr><td>R1</td><td>AUX</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

Big Sports 12 se joue avec un pistolet : il se vise à la souris.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Problèmes connus

<table><thead><tr><th width="335.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Des ballons s'affichent à la place du jeu</td><td>Le <code>.ptn777</code> manque : mettez le <code>.bin777</code> et le <code>.ptn777</code> dans le même zip, ou côte à côte avec le même nom.</td></tr></tbody></table>
