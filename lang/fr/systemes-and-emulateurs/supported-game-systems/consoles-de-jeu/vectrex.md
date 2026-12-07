---
description: Smith Engineering
---

# Vectrex

<div align="left"><figure><img src="../../../.gitbook/assets/image (887).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Présentation

La **Vectrex** (General Consumer Electric, puis Milton Bradley, 1982) est la seule console de salon à **écran vectoriel intégré** : elle trace des lignes lumineuses au lieu d'afficher des pixels, comme les bornes Asteroids ou Tempest. L'écran étant monochrome, chaque jeu était vendu avec un **calque coloré** (overlay) à poser devant l'écran. Sa manette est un **joystick analogique** avec quatre boutons.

Le jeu Mine Storm est intégré à la console. Parmi les autres jeux : Scramble, Berzerk, Star Trek, Spike, Fortress of Narzod ou Web Wars.

{% embed url="https://fr.wikipedia.org/wiki/Vectrex" %}

## En bref

<table><thead><tr><th width="275.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\vectrex</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .gam .vec .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: vecx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun pour vecx ; <code>Vectrex_Bios.bin</code> pour BizHawk</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: vecx, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: vecx, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="141.5">Émulateur</th><th width="147.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: vecx</strong> (défaut)</td><td>Tout le monde</td><td>BIOS intégré, joystick analogique, résolution augmentée, RetroAchievements.</td><td>—</td></tr><tr><td><strong>bizhawk: VectrexHawk</strong></td><td>Utilisateurs de BizHawk</td><td>RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.</td><td>BIOS obligatoire. Pas de joystick analogique.</td></tr></tbody></table>

**En cas de doute, gardez libretro: vecx.**

## BIOS

Le core vecx n'a besoin d'aucun BIOS. BizHawk demande ces fichiers :

<table><thead><tr><th width="176.5">Fichier</th><th width="81.75">Dossier</th><th width="292.75">SHA1</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>Vectrex_Bios.bin</code></td><td><code>bios</code></td><td>B9BBF5BB0EAC52D039A4A993A2D8064B862C9E28</td><td>BizHawk (obligatoire)</td></tr><tr><td><code>VEC_Minestorm.vec</code></td><td><code>bios</code></td><td>65D07426B520DDD3115D40F255511E0FD2E20AE7</td><td>BizHawk : jeu Mine Storm intégré</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="236.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.vec</strong>, <strong>.bin</strong>, <strong>.gam</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs, pour deux joueurs.

<table><thead><tr><th width="286.5">Manette RetroBat</th><th>Vectrex</th></tr></thead><tbody><tr><td>Stick gauche</td><td>Joystick analogique (vecx)</td></tr><tr><td>Croix directionnelle</td><td>Joystick</td></tr><tr><td>EST</td><td>Bouton 1</td></tr><tr><td>SUD</td><td>Bouton 2</td></tr><tr><td>NORD</td><td>Bouton 3</td></tr><tr><td>OUEST</td><td>Bouton 4</td></tr></tbody></table>

Avec vecx, le stick gauche est lu en analogique : il ne sert pas de croix, sauf avec l'option **ANALOGIQUE VERS DPAD**.

| libretro-vecx                             | Bizhawk                                           |
| ----------------------------------------- | ------------------------------------------------- |
| ![](../../../.gitbook/assets/vectrex.png) | ![](../../../.gitbook/assets/vectrex_bizhawk.png) |

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. BizHawk utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                              | Dossier                                     |
| ------------------------------------ | ------------------------------------------- |
| Jeux                                 | `roms\vectrex`                              |
| BIOS                                 | `bios`                                      |
| Core vecx : sauvegardes instantanées | `saves\vectrex\libretro.vecx`               |
| BizHawk : sauvegardes instantanées   | `saves\vectrex\bizhawk\sstates\VectrexHawk` |
| Bezels du Bezel Project              | `decorations\thebezelproject\games\vectrex` |

## Guides

### Afficher les calques des jeux

Les jeux Vectrex ont été pensés pour leur calque coloré. The Bezel Project fournit un bezel par jeu avec son calque : installez-le depuis **MENU PRINCIPAL > MISES À JOUR & TÉLÉCHARGEMENTS > LE BEZEL PROJECT** (système Vectrex). Pour plus de détails, voir la page [**Décorations et bezels**](../../../utilisation-avancee/decorations-and-bezels.md).

### Autres options utiles

<table><thead><tr><th width="123.25">Émulateur</th><th width="279.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td>vecx</td><td><strong>RÉSOLUTION INTERNE</strong></td><td>Trace les lignes en 2X à 4X, plus fines.</td></tr><tr><td>vecx</td><td><strong>VIDÉO > ACTIVER LE RENDU MATÉRIEL</strong></td><td>Rendu par la carte graphique.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="309">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas avec BizHawk</td><td><code>Vectrex_Bios.bin</code> manque dans <code>bios</code>.</td></tr><tr><td>L'image est en noir et blanc</td><td>C'est normal : la Vectrex est monochrome. Installez les bezels du Bezel Project pour avoir les calques colorés.</td></tr><tr><td>Le stick gauche ne répond pas comme une croix</td><td>vecx le lit en analogique : activez <strong>ANALOGIQUE VERS DPAD</strong>, ou utilisez la croix.</td></tr></tbody></table>
