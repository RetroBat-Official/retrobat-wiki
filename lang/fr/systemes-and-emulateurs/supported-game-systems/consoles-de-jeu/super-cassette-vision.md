---
description: Epoch Co.
---

# Super Cassette Vision

<div align="left"><figure><img src="../../../.gitbook/assets/image (898).png" alt="" width="300"><figcaption></figcaption></figure></div>

## Présentation

La **Super Cassette Vision** (Epoch, 1984) succède à la Cassette Vision. Elle utilise un processeur NEC µPD7801 et des manettes détachables à deux boutons ; un pavé de touches (chiffres, CL, EN) se trouve sur la console. Une trentaine de jeux sont sortis au Japon. En France, elle a été distribuée par Yeno.

{% embed url="https://fr.wikipedia.org/wiki/Epoch_Cassette_Vision#Super_Cassette_Vision" %}

## En bref

<table><thead><tr><th width="277.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\scv</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: emuscv</td></tr><tr><td><strong>BIOS</strong></td><td><code>upd7801g.s01</code> (emuscv), <code>scv.zip</code> (MAME)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs ; pavé au clavier avec MAME</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: emuscv, libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="147.75">Émulateur</th><th width="153">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: emuscv</strong> (défaut)</td><td>Tout le monde</td><td>Pavé de la console à l'écran, choix du modèle (japonais ou français Yeno).</td><td>Pas de jeu en réseau.</td></tr><tr><td><strong>libretro: mame</strong></td><td>Utilisateurs de MAME</td><td>Sauvegardes instantanées, jeu en réseau.</td><td>Pavé au clavier.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Pavé au clavier. Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: emuscv.**

## BIOS

<table><thead><tr><th width="133.5">Fichier</th><th width="147.25">Dossier</th><th width="182.75">md5</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>upd7801g.s01</code></td><td><code>bios</code></td><td>635a978fd40db9a18ee44eff449fc126</td><td>BIOS de la console</td><td>libretro: emuscv (obligatoire)</td></tr><tr><td><code>scv.zip</code></td><td><code>bios</code></td><td></td><td><code>upd7801g.s01</code>, <code>epochtv.chr.s02</code>, <code>upd1771c-017.s03</code></td><td>libretro: mame, mame64 (obligatoire)</td></tr><tr><td><code>scv.xml</code></td><td><code>bios\mame\hash</code></td><td></td><td>Liste des cartouches de MAME</td><td>libretro: mame, mame64</td></tr></tbody></table>

emuscv accepte aussi le BIOS sous les noms `upd7801g.bin`, `upd7801g.bios`, `bios.rom` ou `bios.bin`.

## Quel format de jeu ?

<table><thead><tr><th width="105.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>scv</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes. La manette a deux boutons, gauche et droit.

<table><thead><tr><th width="222">Manette RetroBat</th><th>libretro: emuscv</th><th>MAME (libretro: mame, mame64)</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Joystick</td><td>Joystick</td></tr><tr><td>Stick droit</td><td>Joystick</td><td>—</td></tr><tr><td>SUD</td><td>Bouton gauche</td><td>Bouton gauche</td></tr><tr><td>EST</td><td>Bouton droit</td><td>Bouton droit</td></tr><tr><td>L1 / R1</td><td>Bouton gauche / droit</td><td>—</td></tr><tr><td>START</td><td>Les deux boutons et la touche EN du pavé</td><td>—</td></tr><tr><td>SELECT</td><td>Afficher ou masquer le pavé à l'écran</td><td>—</td></tr></tbody></table>

### Pavé de la console

Le pavé (chiffres, CL, EN, POWER, RESET, PAUSE) sert à choisir le niveau ou le nombre de joueurs.

**Avec emuscv**, appuyez sur **SELECT** pour afficher le pavé à l'écran :

* la croix déplace le curseur ;
* EST ou R1 appuie sur la touche et garde le pavé affiché ;
* SUD ou L1 appuie sur la touche et ferme le pavé ;
* START appuie sur EN et ferme le pavé.

Le pavé est aussi au clavier : chiffres `0` à `9`, `Entrée` pour EN, `Retour arrière` ou `Suppr` pour CL, `F9` pour PAUSE, `F11` pour RESET, `F12` pour POWER.

**Avec MAME**, le pavé est au pavé numérique du clavier : `0` à `9`, `-` pour CL, `+` pour EN ; la pause de la console est sur `O`. Pour jouer sans clavier, créez un profil [**PadToKey**](../../../controleurs/pad2key.md) qui place ces touches sur la manette.

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="355.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core emuscv : sauvegardes des cartouches (<code>.save</code>)</td><td><code>saves\scv</code></td></tr><tr><td>Core emuscv : sauvegardes instantanées</td><td><code>saves\scv\libretro.emuscv</code></td></tr><tr><td>Core mame : sauvegardes instantanées</td><td><code>saves\scv\libretro.mame</code></td></tr><tr><td>MAME : sauvegardes instantanées</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Autres options utiles

<table><thead><tr><th width="164.5">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>libretro: emuscv</td><td><strong>ÉMULATION > TYPE DE CONSOLE</strong></td><td>EPOCH (japonaise, 60 Hz), YENO (française, 50 Hz) ou EPOCHLADY.</td></tr><tr><td>libretro: emuscv</td><td><strong>ÉMULATION > DÉSACTIVER LA VÉRIFICATION DU BIOS</strong></td><td>Accepte un BIOS dont le md5 ne correspond pas.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="302.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas avec emuscv</td><td><code>upd7801g.s01</code> manque dans <code>bios</code>, ou son md5 ne correspond pas.</td></tr><tr><td>Le jeu ne démarre pas avec MAME</td><td><code>scv.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr><tr><td>Le jeu reste sur un écran de choix</td><td>Utilisez le pavé de la console : voir <a href="super-cassette-vision.md#pave-de-la-console"><strong>Pavé de la console</strong></a>.</td></tr></tbody></table>
