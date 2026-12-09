---
description: VTech
---

# V.Smile

<div align="left"><figure><img src="../../../../.gitbook/assets/image (903).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

La **V.Smile** (VTech, 2004) est une console éducative pour les enfants de 3 à 8 ans. Ses jeux mêlent aventure et apprentissage (lecture, calcul, logique), souvent avec des personnages connus. La manette a un gros joystick, quatre boutons de couleur et les boutons OK, Aide, Quitter et ABC. La **V.Smile Motion** (2008) ajoute une manette à détection de mouvement.

{% embed url="https://fr.wikipedia.org/wiki/V.Smile" %}

## En bref

<table><thead><tr><th width="300.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\vsmile</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>vsmile.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                   | Pour qui ?           | Points forts                    | Limites                          |
| --------------------------- | -------------------- | ------------------------------- | -------------------------------- |
| **libretro: mame** (défaut) | Tout le monde        | Intégré à RetroArch.            | Pas de sauvegardes instantanées. |
| **mame64** (MAME)           | Utilisateurs de MAME | MAME autonome, toujours à jour. | Pas de sauvegardes instantanées. |

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="169">Fichier</th><th width="154.75">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>vsmile.zip</code></td><td><code>bios</code></td><td><code>vsmile_v100.bin</code>, <code>vsmile_v102.bin</code>, <code>vsmile_v103.bin</code></td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>vsmilem.zip</code></td><td><code>bios</code></td><td>BIOS de la V.Smile Motion</td><td>Modèle V.SMILE MOTION seulement</td></tr><tr><td><code>vsmile_cart.xml</code>, <code>vsmilem_cart.xml</code></td><td><code>bios\mame\hash</code></td><td>Listes des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="96.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong></td><td>Cartouche compressée, ou romset des listes logicielles <code>vsmile_cart</code> / <code>vsmilem_cart</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes.

<table><thead><tr><th width="325.25">Manette RetroBat</th><th>V.Smile</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Joystick</td></tr><tr><td>SUD</td><td>Vert</td></tr><tr><td>EST</td><td>Bleu</td></tr><tr><td>OUEST</td><td>Jaune</td></tr><tr><td>NORD</td><td>Rouge</td></tr><tr><td>L1</td><td>OK</td></tr><tr><td>R1</td><td>Quitter</td></tr><tr><td>L2</td><td>Aide</td></tr><tr><td>R2</td><td>ABC</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Guides

### Autres options utiles

<table><thead><tr><th width="330.25">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>ÉMULATION > MODÈLE DE MACHINE ÉMULÉE</strong></td><td>V.SMILE (par défaut) ou V.SMILE MOTION (cartouches Motion, demande <code>vsmilem.zip</code>).</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="330.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>vsmile.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr><tr><td>Une cartouche Motion ne démarre pas</td><td>Choisissez le modèle <strong>V.SMILE MOTION</strong> et placez <code>vsmilem.zip</code> dans <code>bios</code>.</td></tr><tr><td>Le modèle V.SMILE PRO ne fonctionne pas</td><td>Normal : MAME ne l'émule pas encore.</td></tr></tbody></table>
