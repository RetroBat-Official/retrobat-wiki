# Jeux TV portables

<div align="left"><figure><img src="../../../.gitbook/assets/image (952).png" alt="" width="431"><figcaption></figcaption></figure></div>

## Présentation

Les **jeux TV portables** (« plug and play ») sont des manettes ou des petits boîtiers qui contiennent leurs jeux et se branchent directement sur la télévision. Vendus surtout dans les années 2000 par Jakks Pacific, Radica, VTech, Atari, Namco, Senario… ils proposaient des compilations de jeux d'arcade, des jeux sous licence (Disney, Marvel, Star Wars…) ou des jeux de sport avec capteurs de mouvement.

RetroBat les lance avec **MAME**, qui émule leurs puces (XaviX, SunPlus et d'autres).

{% embed url="https://fr.wikipedia.org/wiki/Jeu_TV_portable" %}

## En bref

<table><thead><tr><th width="302.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\tvgames</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="152.75">Émulateur</th><th width="143.5">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Menu RetroArch, sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour : plus d'appareils reconnus.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.** Si un appareil ne démarre pas, essayez **mame64**.

## BIOS

Aucun BIOS n'est nécessaire : chaque appareil est une machine complète dans MAME.

## Quel format de jeu ?

<table><thead><tr><th width="179">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Romset MAME de l'appareil.</td></tr></tbody></table>

Le nom du fichier doit être celui du romset MAME. Pour un clone (une autre version d'un même appareil), le romset parent doit être dans le même dossier.

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. Les boutons changent d'un appareil à l'autre.

<table><thead><tr><th width="322.75">Manette RetroBat</th><th>Jeu TV</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix ou joystick de l'appareil</td></tr><tr><td>SUD, EST, OUEST, NORD, L1, R1…</td><td>Boutons d'action</td></tr><tr><td>START, SELECT</td><td>Boutons Start, Select, Menu… selon l'appareil</td></tr></tbody></table>

Le menu de MAME, **Entrées (cette machine)**, liste les boutons de l'appareil et leur place sur la manette. Avec **mame64**, il s'ouvre avec **SELECT + SUD** ou la touche **TAB**.

Les jeux à capteurs de mouvement (raquette, batte, épée…) ne se jouent pas, ou mal, à la manette.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                              | Dossier                       |
| ------------------------------------ | ----------------------------- |
| Core mame : sauvegardes instantanées | `saves\tvgames\libretro.mame` |
| MAME : sauvegardes des jeux          | `saves\mame\nvram`            |
| MAME : sauvegardes instantanées      | `saves\mame\states`           |
| MAME : configuration des touches     | `saves\mame\cfg`              |
| Captures d'écran                     | `screenshots`                 |

## Problèmes connus

<table><thead><tr><th width="304">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td>Le romset ne correspond pas à la version de MAME, ou c'est un clone sans son romset parent. Essayez aussi <strong>mame64</strong>.</td></tr><tr><td>Un appareil démarre mais reste sur un écran noir ou ne réagit pas</td><td>Certains appareils sont encore mal émulés par MAME (statut « non fonctionnel ») : rien à régler dans RetroBat.</td></tr><tr><td>Le jeu ne réagit pas à START</td><td>Regardez le menu <strong>Entrées (cette machine)</strong> de MAME : le bouton de départ n'est pas le même sur tous les appareils.</td></tr></tbody></table>
