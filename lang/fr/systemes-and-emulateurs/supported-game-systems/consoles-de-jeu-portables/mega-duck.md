---
description: Cougar Boy
---

# Mega Duck

<div align="left"><figure><img src="../../../.gitbook/assets/image (912).png" alt="" width="212"><figcaption></figcaption></figure></div>

## Présentation

La **Mega Duck** (Welback Holdings, 1993) est une console portable fabriquée à Hong Kong. En France, elle a été vendue sous le nom de **Cougar Boy**. Son matériel est très proche de celui de la Game Boy (même processeur, écran monochrome de même taille), mais ses cartouches ne sont pas compatibles. Une vingtaine de jeux sont sortis.

{% embed url="https://fr.wikipedia.org/wiki/Mega_Duck" %}

## En bref

<table><thead><tr><th width="267.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\megaduck</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: sameduck</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: sameduck, libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: sameduck</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="159">Émulateur</th><th width="154">Pour qui ?</th><th width="264.5">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: sameduck</strong> (défaut)</td><td>Tout le monde</td><td>Version de SameBoy adaptée à la Mega Duck, très précise. RetroAchievements, sauvegardes instantanées.</td><td>Pas de jeu en réseau.</td></tr><tr><td><strong>libretro: mame</strong></td><td>Jeu en réseau</td><td>Sauvegardes instantanées, jeu en réseau.</td><td>Pas de RetroAchievements.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis. Pas de RetroAchievements.</td></tr></tbody></table>

**En cas de doute, gardez libretro: sameduck.**

## BIOS

Aucun BIOS n'est nécessaire. MAME utilise la liste des cartouches `megaduck.xml` (dossier `bios\mame\hash`), fournie avec RetroBat.

## Quel format de jeu ?

<table><thead><tr><th width="145.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>megaduck</code> de MAME (MAME seulement).</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes. Les boutons sont placés comme sur la Game Boy.

<table><thead><tr><th width="306.5">Manette RetroBat</th><th>Mega Duck</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Vibrations

Avec **libretro: sameduck**, la manette vibre par défaut au rythme des sons du jeu (explosions, chocs). **CONTRÔLES > DÉSACTIVER LES VIBRATIONS** les coupe.

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                       | Dossier                            |
| --------------------------------------------- | ---------------------------------- |
| libretro: sameduck : sauvegardes instantanées | `saves\megaduck\libretro.sameduck` |
| libretro: mame : sauvegardes instantanées     | `saves\megaduck\libretro.mame`     |
| MAME : sauvegardes instantanées               | `saves\mame\states`                |

## Problèmes connus

<table><thead><tr><th width="296.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Pas de succès RetroAchievements</td><td>Ils ne marchent qu'avec <strong>libretro: sameduck</strong>.</td></tr><tr><td>La manette vibre sans raison</td><td>Vibrations simulées d'après le son : activez <strong>DÉSACTIVER LES VIBRATIONS</strong>.</td></tr></tbody></table>
