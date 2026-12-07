---
description: Magnavox / Philips
---

# Videopac (Odyssey²)

<div align="left"><figure><img src="../../../.gitbook/assets/image (885).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Présentation

L'**Odyssey²** (Magnavox, 1978), vendue en Europe sous le nom de **Videopac G7000** (Philips), est l'une des premières consoles à cartouches. Elle se distingue par son **clavier intégré**, utilisé par les jeux éducatifs et pour choisir le mode de jeu. Elle est suivie en 1983 du **Videopac+ G7400**, aux graphismes améliorés.

Parmi ses jeux marquants : K.C. Munchkin!, Quest for the Rings, Pick Axe Pete!, Killer Bees! ou Attack of the Timelord!

{% embed url="https://fr.wikipedia.org/wiki/Videopac" %}

## En bref

<table><thead><tr><th width="272.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\odyssey2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: o2em</td></tr><tr><td><strong>BIOS</strong></td><td><code>o2rom.bin</code> (o2em), romsets MAME (MAME)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (o2em, BizHawk)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: o2em, libretro: mame, BizHawk ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: o2em, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="170.25">Émulateur</th><th>Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: o2em</strong> (défaut)</td><td>Tout le monde</td><td>Simple, clavier virtuel, touches 0 à 6 sur la manette, RetroAchievements.</td><td>—</td></tr><tr><td><strong>libretro: mame</strong></td><td>Utilisateurs de MAME</td><td>Tous les modèles (Videopac+, Jopac, Odyssey 3), cartouche vocale, jeu en réseau.</td><td>BIOS MAME. Touches de la console au clavier.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>Mêmes modèles que le core mame, avec MAME autonome.</td><td>Sauvegardes instantanées par raccourcis.</td></tr><tr><td><strong>bizhawk: O2Hawk</strong></td><td>Utilisateurs de BizHawk</td><td>RetroAchievements, sauvegardes instantanées dans le menu de RetroBat, mode G7400.</td><td>—</td></tr></tbody></table>

**En cas de doute, gardez libretro: o2em.**

## BIOS

<table><thead><tr><th width="117.75">Fichier</th><th width="79.25">Dossier</th><th width="335">MD5</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>o2rom.bin</code></td><td><code>bios</code></td><td>562d5ebf9e030a40d6fabfc2f33139fd</td><td>o2em, BizHawk : Odyssey² / Videopac G7000 (obligatoire)</td></tr><tr><td><code>c52.bin</code></td><td><code>bios</code></td><td>f1071cdb0b6b10dde94d3bc8a6146387</td><td>o2em, BizHawk : Videopac C52 (France)</td></tr><tr><td><code>g7400.bin</code></td><td><code>bios</code></td><td>c500ff71236068e0dc0d0603d265ae76</td><td>o2em, BizHawk : Videopac+ G7400</td></tr><tr><td><code>jopac.bin</code></td><td><code>bios</code></td><td>279008e4a0db2dc5f1c048853b033828</td><td>o2em : Jopac JO7400 (France)</td></tr></tbody></table>

Avec MAME, placez dans `bios` le romset du modèle émulé (`videopac.zip` par défaut, `videopacp.zip`, `videopacf.zip`, `odyssey2.zip`, `odyssey3.zip`, `jopac.zip`) et ses dépendances (`i8244.zip`, `i8245.zip`, `ef9340_1.zip`), ainsi que `voice.zip` pour la cartouche vocale.

## Quel format de jeu ?

<table><thead><tr><th width="176.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Cartouche compressée, ou romset MAME (liste logicielle <code>videopac</code>).</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour o2em et BizHawk. Beaucoup de jeux demandent une touche du clavier au démarrage (choix du jeu ou du nombre de joueurs) : avec o2em, les touches 0 à 6 sont sur la manette, les autres sur le clavier virtuel.

| Manette RetroBat     | libretro: o2em  | BizHawk  |
| -------------------- | --------------- | -------- |
| Croix directionnelle | Joystick        | Joystick |
| SUD                  | Action          | Action   |
| NORD                 | 0               | —        |
| L1 / R1              | 1 / 2           | —        |
| L2 / R2              | 3 / 4           | —        |
| L3 / R3              | 5 / 6           | —        |
| SELECT               | Clavier virtuel | —        |

Le clavier du PC sert de clavier de la console avec tous les émulateurs. Avec BizHawk et MAME, les touches de la console ne sont pas sur la manette : utilisez le clavier ou un profil [**PadToKey**](../../../controleurs/pad2key.md).

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME et BizHawk utilisent les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="339">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\odyssey2</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><code>saves\odyssey2\libretro.&#x3C;core></code> (ex. <code>saves\odyssey2\libretro.o2em</code>)</td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\odyssey2\bizhawk\sstates\O2Hawk</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Autres options utiles

<table><thead><tr><th width="109.5">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>o2em</td><td><strong>ÉMULATION > FORCER LE TYPE DE CONSOLE</strong></td><td>Odyssey² (par défaut), Videopac C52, Videopac+ G7400 ou Jopac. Demande le BIOS correspondant.</td></tr><tr><td>o2em</td><td><strong>CONTRÔLES > INVERSER LES MANETTES DE JEU</strong></td><td>Pour les jeux qui lisent la manette du port 2.</td></tr><tr><td>o2em</td><td><strong>RENDU VISUEL > EFFET DE RÉMANENCE CRT</strong></td><td>Nécessaire à certains effets visuels (clignotements).</td></tr><tr><td>BizHawk</td><td><strong>ÉMULATION > ÉMULER LA G7400</strong></td><td>Lance la console en Videopac+ G7400.</td></tr><tr><td>MAME</td><td><strong>ÉMULATION > MODÈLE DE MACHINE ÉMULÉE</strong></td><td>Choix du modèle (Videopac G7000 par défaut).</td></tr><tr><td>MAME</td><td><strong>ÉMULATION > UTILISER LA CARTOUCHE VOCALE</strong></td><td>Cartouche The Voice, pour les jeux parlants (demande <code>voice.zip</code>).</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="306.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas, écran noir</td><td><code>o2rom.bin</code> manque dans <code>bios</code> (o2em, BizHawk), ou le romset MAME du modèle manque (MAME).</td></tr><tr><td>Le jeu reste sur un écran « SELECT GAME »</td><td>Appuyez sur une touche du clavier (1, 2…) : L1 / R1 avec o2em, ou le clavier.</td></tr><tr><td>Le joystick ne répond pas</td><td>Le jeu lit la manette du port 2 : activez <strong>INVERSER LES MANETTES DE JEU</strong> (o2em).</td></tr><tr><td>Un jeu Videopac+ s'affiche mal</td><td>Choisissez Videopac+ G7400 (<strong>FORCER LE TYPE DE CONSOLE</strong>, <strong>ÉMULER LA G7400</strong> ou <strong>MODÈLE DE MACHINE ÉMULÉE</strong>).</td></tr></tbody></table>
