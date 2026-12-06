---
description: SNK
---

# Hyper Neo Geo 64

<div align="left"><figure><img src="../../../.gitbook/assets/image (857).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

L'**Hyper Neo-Geo 64** est la carte d'arcade 3D de SNK, sortie en 1997. Elle devait succéder à la Neo-Geo MVS en passant à la 3D, avec un processeur 64 bits de la même famille que celui de la Nintendo 64. Trop chère et arrivée face aux cartes 3D de Sega et Namco, elle est abandonnée en 1999 après seulement 7 jeux.

<details>

<summary>Les 7 jeux de l'Hyper Neo-Geo 64</summary>

| Romset     | Jeu                               | Genre          |
| ---------- | --------------------------------- | -------------- |
| `roadedge` | Road's Edge / Round Trip RV       | Course         |
| `sams64`   | Samurai Shodown 64                | Combat         |
| `xrally`   | Xtreme Rally / Off Beat Racer!    | Course         |
| `bbust2`   | Beast Busters: Second Nightmare   | Tir (pistolet) |
| `sams64_2` | Samurai Shodown 64: Warriors Rage | Combat         |
| `fatfurwa` | Fatal Fury: Wild Ambition         | Combat         |
| `buriki`   | Buriki One                        | Combat         |

</details>

{% embed url="https://fr.wikipedia.org/wiki/Hyper_Neo-Geo_64" %}

## En bref

<table><thead><tr><th width="277.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\neogeo64</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>hng64.zip</code> (obligatoire)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs (boutons réglés jeu par jeu pour le core mame)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non garanties sur cette carte (core mame ; MAME par raccourcis)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>core mame (non garanti sur cette carte)</td></tr><tr><td><strong>Pistolets</strong></td><td>MAME (Beast Busters: Second Nightmare)</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="167">Émulateur</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>La version actuelle de MAME dans RetroArch : les 7 jeux sont jouables, boutons réglés jeu par jeu.</td><td>Graphismes et son encore imparfaits. Demande un processeur puissant.</td></tr><tr><td><strong>mame64</strong></td><td>Le MAME officiel, avec tous ses réglages. Même émulation que le core mame.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**Gardez libretro: mame.** L'émulation de cette carte n'est jouable que dans les versions récentes de MAME.

## BIOS

<table><thead><tr><th width="144.5">Fichier</th><th width="229.75">Dossier</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>hng64.zip</code></td><td><code>bios</code> ou <code>roms\neogeo64</code></td><td>tous les émulateurs</td></tr></tbody></table>

`hng64.zip` est le BIOS de la carte au format MAME. Prenez celui de la même version de MAME que vos jeux. Il contient le BIOS de quatre régions : **ÉMULATION > CHOIX DU BIOS** choisit la région (Japon, USA, Export, Corée ; Export par défaut). La région change la langue et certains textes des jeux.

RetroBat vérifie la présence de `hng64.zip`.

## Quel format de jeu ?

Les jeux sont des romsets MAME `.zip` ou `.7z`, à garder compressés et sous leur nom d'origine (`fatfurwa.zip`, `sams64.zip`…). Le romset doit correspondre à la version de MAME de l'émulateur : la dernière version de MAME pour le core mame et pour mame64.

Pour le détail des romsets (non-merged, split, merged), voir la page [**Le Guide Arcade**](../../arcade-guide.md).

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. **SELECT** met une pièce, **START** lance la partie.

**Jeux de combat** (Samurai Shodown 64, Warriors Rage, Fatal Fury: Wild Ambition, Buriki One) : 4 boutons.

<table><thead><tr><th width="237.75">Manette RetroBat</th><th>Jeux de combat</th></tr></thead><tbody><tr><td>OUEST</td><td>Bouton 1</td></tr><tr><td>SUD</td><td>Bouton 2</td></tr><tr><td>EST</td><td>Bouton 3</td></tr><tr><td>NORD</td><td>Bouton 4</td></tr></tbody></table>

* **Core mame** : boutons réglés jeu par jeu (Buriki One utilise la disposition par défaut, la même).
* **MAME** : même disposition pour tous les jeux.

**Jeux de course** (Road's Edge, Xtreme Rally) : le stick gauche tourne le volant, **R2** accélère, **L2** freine. Les autres boutons servent aux vues, aux changements de vitesse et au choix de la musique.

**Beast Busters: Second Nightmare** : jeu de tir à trois joueurs. Dans la borne, chaque joueur a un fusil fixe. MAME l'émule comme un stick analogique : visez avec le stick gauche (ou la souris), le bouton 1 tire, le bouton 2 recharge, le bouton 3 lance une grenade.

### Sticks arcade

Sur un stick arcade, réglez **CONTRÔLES > DISPOSITION DES BOUTONS** selon votre panneau (core mame, MAME). Pour plus de détails, voir la page [**Sticks arcade**](../../../controleurs/supported-controllers/arcade-sticks.md).

### Pistolets

Pour jouer à Beast Busters: Second Nightmare au pistolet, utilisez MAME (mame64) : RetroBat y règle la visée des pistolets (**PISTOLETS > ACTIVER LES PISTOLETS**). Pour plus de détails, voir la page [**Pistolets**](../../../controleurs/supported-controllers/lightguns/).

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../navigation/hotkeys.md)). Avec le core mame, le menu de MAME s'ouvre avec **START + SUD**.

**MAME (mame64)**

| Raccourci          | Action                 | Clavier        |
| ------------------ | ---------------------- | -------------- |
| **HOTKEY + START** | Quitter                | ÉCHAP          |
| HOTKEY + SUD       | Menu de MAME           | TAB            |
| HOTKEY + OUEST     | Sauvegarde instantanée | F2             |
| HOTKEY + NORD      | Chargement instantané  | F4             |
| HOTKEY + DROITE    | Avance rapide          | ESPACE         |
| HOTKEY + GAUCHE    | Retour en arrière      | RETOUR ARRIÈRE |
| —                  | Pause                  | P              |

## Dossiers

| Contenu                                        | Dossier                                                                                       |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Jeux                                           | `roms\neogeo64`                                                                               |
| BIOS `hng64.zip`                               | `bios` ou `roms\neogeo64`                                                                     |
| Core mame et MAME : mémoire des bornes (NVRAM) | `saves\mame\nvram`                                                                            |
| Core mame : sauvegardes instantanées           | `saves\neogeo64\libretro.mame`                                                                |
| MAME : sauvegardes instantanées                | `saves\mame\states`                                                                           |
| Réglages par jeu (cfg)                         | `saves\mame\cfg`                                                                              |
| Boutons réglés jeu par jeu (core mame)         | `system\resources\inputmapping\libretro_mame.yml` (copie modifiable dans `user\inputmapping`) |
| Captures d'écran                               | `screenshots`                                                                                 |

## Guides

### Menu de service

Le menu de service de la borne règle la difficulté, le temps des rounds, le jeu gratuit… Avec MAME (mame64), **R3** ouvre le menu de test, **L3** sert de bouton Service pour s'y déplacer (au clavier : **0** et **9**).

### Puissance nécessaire

L'Hyper Neo-Geo 64 est l'une des cartes les plus lourdes de MAME. Sur un PC modeste, le jeu ralentit ou le son saccade. Le core mame et MAME demandent la même puissance.

## Problèmes connus

<table><thead><tr><th width="316.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas, un fichier manque</td><td><code>hng64.zip</code> manque, ou ne correspond pas à la version de MAME (voir <a href="hyper-neo-geo-64.md#bios"><strong>BIOS</strong></a>). Vérifiez aussi que le romset correspond à la version de MAME.</td></tr><tr><td>Polygones manquants, textures ou son incorrects</td><td>L'émulation de la carte est encore imparfaite dans MAME.</td></tr><tr><td>Le jeu ralentit</td><td>Le PC manque de puissance (voir <a href="hyper-neo-geo-64.md#puissance-necessaire"><strong>Puissance nécessaire</strong></a>).</td></tr><tr><td>Une sauvegarde instantanée ne se charge pas, le jeu en réseau se désynchronise</td><td>MAME indique que les sauvegardes instantanées ne sont pas garanties sur cette carte, et le jeu en réseau en dépend.</td></tr></tbody></table>
