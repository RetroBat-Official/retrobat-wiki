# LCD Games

<div align="left"><figure><img src="../../../.gitbook/assets/image (911).png" alt="" width="501"><figcaption></figcaption></figure></div>

## Présentation

Les **jeux LCD** sont les jeux électroniques de poche des années 1980 et 1990 : Tiger Electronics, Konami, Bandai, Casio, Tomy, Nelsonic… Chaque appareil ne contient qu'un jeu, qui affiche des figures fixes sur un écran à cristaux liquides (LCD). Beaucoup adaptaient des jeux d'arcade ou des licences célèbres (films, dessins animés, Sonic, Mortal Kombat…).

Les **Game & Watch** de Nintendo ont leur propre système dans RetroBat. Le système **LCD Games** accueille les autres marques.

{% embed url="https://fr.wikipedia.org/wiki/Jeu_%C3%A9lectronique_de_poche" %}

## En bref

<table><thead><tr><th width="279"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\lcdgames</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis ; pas avec libretro: gw</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

Par défaut, **LCD Games** est groupé avec le système **Game & Watch** : ses jeux apparaissent dans le groupe Game & Watch. Pour le séparer, voir la page [**Vue des systèmes et des jeux**](../../../navigation/system-view-and-game-view.md#systemes-groupes), section _Systèmes groupés_.

## Quel émulateur choisir ?

Les deux familles d'émulateurs n'utilisent pas les mêmes fichiers : un jeu `.mgw` ne marche qu'avec **libretro: gw**, un romset MAME qu'avec MAME.

<table><thead><tr><th width="154">Émulateur</th><th width="163.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Émulation de la vraie puce de chaque jeu : des centaines de jeux. Sauvegardes instantanées, jeu en réseau.</td><td>Romsets MAME, et fichier d'artwork à ajouter pour avoir le décor.</td></tr><tr><td><strong>libretro: gw</strong></td><td>Jeux du pack libretro: gw</td><td>Simulateurs prêts à jouer, décor de l'appareil compris.</td><td>Quelques jeux seulement, et uniquement en <code>.mgw</code> compressé en <code>.zip</code> dans ce système. Pas de sauvegarde instantanée ni de jeu en réseau.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>Mêmes jeux que libretro: mame, avec MAME autonome.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

Le pack de libretro: gw contient surtout des Game & Watch : il est décrit sur la page **Game & Watch**.

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="109.5">Format</th><th width="187.75">Émulateur</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong></td><td>MAME</td><td>Romset MAME du jeu (par exemple <code>tgaiden.zip</code> pour Ninja Gaiden de Tiger). L'écran LCD est inclus dans le romset.</td></tr><tr><td><strong>.zip</strong></td><td>libretro: gw</td><td>Simulateur <code>.mgw</code> compressé en <code>.zip</code>.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. Les boutons changent d'un jeu à l'autre.

### MAME (libretro: mame et mame64)

<table><thead><tr><th width="301.5">Manette RetroBat</th><th>Jeu LCD</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix ou boutons de direction</td></tr><tr><td>SUD, EST, OUEST, NORD, L1, R1…</td><td>Boutons d'action du jeu</td></tr><tr><td>START, SELECT</td><td>Boutons Start, Select, Mode… selon le jeu</td></tr></tbody></table>

Le menu de MAME, **Entrées (cette machine)**, liste les boutons du jeu et leur place sur la manette. Avec **mame64**, il s'ouvre avec **SELECT + SUD** ou la touche **TAB**.

### libretro: gw

<table><thead><tr><th width="240.25">Manette RetroBat</th><th>Action</th></tr></thead><tbody><tr><td>START</td><td>Affiche ou cache l'aide : les boutons du jeu sur la manette</td></tr><tr><td>SELECT</td><td>Ouvre le menu, puis passe au choix suivant (Game A, Game B, Time, Zoom…)</td></tr><tr><td>START (menu ouvert)</td><td>Valide le choix</td></tr></tbody></table>

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                       | Dossier                        |
| --------------------------------------------- | ------------------------------ |
| libretro: gw : sauvegardes (meilleurs scores) | `saves\lcdgames`               |
| libretro: mame : sauvegardes instantanées     | `saves\lcdgames\libretro.mame` |
| MAME : sauvegardes des jeux                   | `saves\mame\nvram`             |
| MAME : sauvegardes instantanées               | `saves\mame\states`            |
| MAME : configuration des touches              | `saves\mame\cfg`               |
| Artwork (décor des jeux MAME)                 | `saves\mame\artwork`           |
| Captures d'écran                              | `screenshots`                  |

## Guides

### Jouer avec MAME

1. Copiez le romset MAME du jeu (par exemple `tgaiden.zip`) dans `roms\lcdgames`.

<div align="left"><figure><img src="../../../.gitbook/assets/image (916).png" alt=""><figcaption></figcaption></figure></div>

2. Copiez son artwork (un `.zip` au même nom, par exemple `tgaiden.zip`) dans `saves\mame\artwork`. Sans lui, le jeu tourne, mais seul l'écran LCD s'affiche, sans le décor de l'appareil.

<div align="left"><figure><img src="../../../.gitbook/assets/image (917).png" alt=""><figcaption></figcaption></figure></div>

3. Mettez à jour la liste des jeux.

### Autres options utiles

| Émulateur              | Option                                    | Effet                                     |
| ---------------------- | ----------------------------------------- | ----------------------------------------- |
| libretro: mame, mame64 | **RENDU VISUEL > DÉSACTIVER DÉCORATIONS** | Affiche l'écran LCD seul, sans l'artwork. |

## Problèmes connus

<table><thead><tr><th width="330.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Jeu MAME sans décor, seulement l'écran LCD</td><td>Ajoutez l'artwork du jeu dans <code>saves\mame\artwork</code>, au même nom que le romset, et vérifiez que <strong>DÉSACTIVER DÉCORATIONS</strong> n'est pas activé.</td></tr><tr><td>Un jeu ne démarre pas avec libretro: gw</td><td>Ce core ne lit que les <code>.mgw</code> : un romset MAME ne marche qu'avec <strong>libretro: mame</strong> ou <strong>mame64</strong>.</td></tr><tr><td>Le jeu ne réagit pas à START</td><td>Le bouton de mise en marche n'est pas le même dans tous les jeux : regardez le menu <strong>Entrées (cette machine)</strong> de MAME.</td></tr><tr><td>Les jeux LCD n'apparaissent pas dans la liste des systèmes</td><td>Ils sont dans le groupe <strong>Game &#x26; Watch</strong>.</td></tr></tbody></table>
