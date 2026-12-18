# Lutro

<div align="left"><figure><img src="../../../.gitbook/assets/image (947).png" alt="" width="428"><figcaption></figcaption></figure></div>

## Présentation

**Lutro** est un petit moteur de jeu en **Lua** créé par l'équipe libretro. Il reprend une partie des fonctions de LÖVE, sous le nom `lutro`, et tourne comme un core de RetroArch. Les jeux Lutro sont surtout des jeux d'exemple et des créations amateurs.

Les jeux faits pour LÖVE ne marchent en général pas avec Lutro, qui n'a qu'une partie des fonctions de LÖVE. Ils ont leur propre système, [**LÖVE**](loeve.md).

{% embed url="https://lutro.libretro.com/" %}

## En bref

<table><thead><tr><th width="299"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\lutro</code></td></tr><tr><td><strong>Extensions</strong></td><td>.love .lua .lutro .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: lutro</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non (sauf jeux prévus pour)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="134">Émulateur</th><th width="139.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: lutro</strong> (défaut)</td><td>Tout le monde</td><td>Seul émulateur de ces jeux. Menu RetroArch, bezels, shaders.</td><td>Pas de sauvegarde instantanée pour la plupart des jeux.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="125.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.lutro</strong></td><td>Le jeu dans une archive zip renommée en <code>.lutro</code>. Format conseillé. Le fichier <code>main.lua</code> doit être à la racine de l'archive.</td></tr><tr><td><strong>.lua</strong></td><td>Jeu non compressé, dans son propre dossier : <code>roms\lutro\&#x3C;jeu>\main.lua</code>. Lutro charge <code>main.lua</code> du dossier du fichier lancé.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Ne marchent que pour un jeu fait d'un seul fichier <code>main.lua</code>. Pour un jeu complet, renommez le <code>.zip</code> en <code>.lutro</code>.</td></tr><tr><td><strong>.love</strong></td><td>Pas ouvert par Lutro. Si c'est bien un jeu Lutro, renommez-le en <code>.lutro</code>.</td></tr></tbody></table>

Avec un jeu en `.lua`, EmulationStation affiche chaque fichier `.lua` du dossier comme un jeu : lancez `main.lua`, ou préférez le format `.lutro`.

## Contrôles

RetroBat configure automatiquement la manette (RetroPad). Chaque jeu choisit ses touches : en général la croix pour se déplacer et SUD ou EST pour l'action principale.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                                         | Dossier                   |
| --------------------------------------------------------------- | ------------------------- |
| Jeu `.lutro` décompressé pendant la partie (effacé en quittant) | `saves\lutro\lutro\<jeu>` |
| Captures d'écran                                                | `screenshots`             |

## Problèmes connus

<table><thead><tr><th width="316.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Retour immédiat à EmulationStation</td><td>Le fichier <code>main.lua</code> n'est pas à la racine de l'archive : recompressez le contenu du dossier du jeu, pas le dossier lui-même.</td></tr><tr><td>Un jeu <code>.zip</code>, <code>.7z</code> ou <code>.love</code> ne démarre pas</td><td>Renommez l'archive (zip) en <code>.lutro</code> (voir <a href="lutro.md#quel-format-de-jeu"><strong>Quel format de jeu ?</strong></a>).</td></tr><tr><td>Un jeu LÖVE ne marche pas</td><td>Lutro n'a qu'une partie des fonctions de LÖVE : utilisez le système <a href="loeve.md"><strong>LÖVE</strong></a>.</td></tr><tr><td>La sauvegarde instantanée ne marche pas</td><td>Le jeu ne la prévoit pas : c'est le cas de la plupart des jeux Lutro.</td></tr></tbody></table>
