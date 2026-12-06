---
description: Hori, Nintendo
---

# Super Game Boy

<div align="left"><figure><img src="../../../../.gitbook/assets/image (869).png" alt="" width="353"><figcaption></figcaption></figure></div>

## Présentation

Le **Super Game Boy** est un adaptateur de Nintendo sorti en 1994. Branché dans le port cartouche de la Super Nintendo, il accueille une cartouche Game Boy et affiche le jeu sur la télévision, avec une manette de salon. Il ajoute une bordure décorative autour de l'image et colore les jeux en quatre teintes.

Les jeux prévus pour lui vont plus loin : bordures dédiées, plusieurs palettes, sons de la Super Nintendo, parfois des modes à deux joueurs (Donkey Kong, Kirby's Dream Land 2, Pokémon Rouge, Bleu et Jaune, Space Invaders…). Le **Super Game Boy 2**, sorti seulement au Japon en 1998, ajoute un port pour le câble Game Link et tourne à la vitesse exacte du Game Boy (le premier modèle est environ 2 % plus rapide).

Les jeux sont des jeux Game Boy : les boutons et la plupart des options sont décrits sur la page [**Game Boy**](../../consoles-de-jeu-portables/nintendo-consoles-de-jeu-portables/game-boy.md).

{% embed url="https://fr.wikipedia.org/wiki/Super_Game_Boy" %}

## En bref

<table><thead><tr><th width="261.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\sgb</code></td></tr><tr><td><strong>Extensions</strong></td><td>.gb .gbc .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mgba</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun avec l'émulateur par défaut (<code>SGB1.sfc</code> ou <code>SGB2.sfc</code> nécessaire pour mesen-s, bsnes et Mesen)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, BizHawk ; Mesen par raccourcis ; mGBA par son menu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                        | Pour qui ?              | Points forts                                                                                                 | Limites                                                                                                                                                              |
| -------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **libretro: mgba** (défaut)      | Tout le monde           | Aucun fichier à ajouter, bordures et palettes du Super Game Boy, RetroAchievements, jeu en réseau.           | Les fonctions qui demandent la Super Nintendo ne sont pas reproduites (voir [**Émulation de la Super Nintendo**](super-game-boy.md#emulation-de-la-super-nintendo)). |
| **libretro: sameboy**            | Puristes                | Émulation très précise, ROM de démarrage et bordures intégrées : aucun fichier à ajouter. RetroAchievements. | Même limite que mgba.                                                                                                                                                |
| **libretro: mesen-s**            | Puristes                | Émule la Super Nintendo avec la vraie cartouche Super Game Boy : tout est reproduit.                         | `SGB1.sfc` ou `SGB2.sfc` nécessaire.                                                                                                                                 |
| **libretro: bsnes**              | Puristes                | Émule la Super Nintendo avec la vraie cartouche Super Game Boy.                                              | `SGB1.sfc` ou `SGB2.sfc` nécessaire. Plus gourmand.                                                                                                                  |
| **libretro: gearboy**            | Curieux                 | Émulateur récent, bordures du Super Game Boy.                                                                | Même limite que mgba.                                                                                                                                                |
| **mesen**                        | Utilisateurs de Mesen   | Mesen 2, avec la vraie cartouche Super Game Boy, outils de débogage.                                         | `SGB1.sfc` ou `SGB2.sfc` nécessaire. Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                                                              |
| **mgba** (autonome)              | Utilisateurs de mGBA    | mGBA pour Windows.                                                                                           | Seuls les jeux prévus pour le Super Game Boy l'utilisent. Pas de RetroAchievements.                                                                                  |
| **bizhawk: BSNES**, **Gambatte** | Utilisateurs de BizHawk | RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.                                        | —                                                                                                                                                                    |

**En cas de doute, gardez libretro: mgba.**

## BIOS

Aucun fichier n'est nécessaire avec l'émulateur par défaut (mgba) ni avec sameboy.

mesen-s, bsnes et Mesen émulent la Super Nintendo : ils ont besoin du programme de la cartouche Super Game Boy, `SGB1.sfc` ou `SGB2.sfc`. Sans lui, bsnes ne démarre pas le jeu, Mesen affiche une erreur et mesen-s lance le jeu sans Super Game Boy. Quand les deux fichiers sont présents, mesen-s et Mesen utilisent le Super Game Boy 2, bsnes le Super Game Boy (voir [**Super Game Boy ou Super Game Boy 2**](super-game-boy.md#super-game-boy-ou-super-game-boy-2)).

| Fichier         | Description                          | Utilisé par                     | Dossier | md5                              |
| --------------- | ------------------------------------ | ------------------------------- | ------- | -------------------------------- |
| `sgb_boot.bin`  | ROM de démarrage du Super Game Boy   | core mgba, mGBA, BizHawk        | `bios`  | d574d4f9c12f305074798f54c091a8b4 |
| `sgb2_boot.bin` | ROM de démarrage du Super Game Boy 2 | mGBA, BizHawk                   | `bios`  | e0430bca9925fb9882148fd2dc2418c1 |
| `SGB1.sfc`      | Cartouche Super Game Boy             | core mesen-s, core bsnes, Mesen | `bios`  | b15ddb15721c657d82c5bab6db982ee9 |
| `SGB2.sfc`      | Cartouche Super Game Boy 2           | core mesen-s, core bsnes, Mesen | `bios`  | 8ecd73eb4edf7ed7e81aef1be80031d5 |

Tous ces fichiers sont optionnels et contrôlés par RetroBat. Le core mgba lit la ROM de démarrage sous le nom `sgb_bios.bin` : RetroBat la copie depuis `sgb_boot.bin`.

## Quel format de jeu ?

<table><thead><tr><th width="197.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.gb</strong></td><td>Image d'une cartouche Game Boy.</td></tr><tr><td><strong>.gbc</strong></td><td>Image d'une cartouche Game Boy Color (cartouches noires, compatibles Game Boy).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr></tbody></table>

Dans ce système, tous les jeux tournent sur le Super Game Boy, même ceux qui ne sont pas prévus pour lui (bordure et palette par défaut). Les jeux compatibles Game Boy Color perdent leurs couleurs Game Boy Color et prennent celles du Super Game Boy. Les jeux réservés au Game Boy Color (cartouches transparentes) ne fonctionnent pas sur le Super Game Boy : rangez-les dans `roms\gbc`.

## Contrôles

RetroBat configure automatiquement les manettes. Les boutons sont ceux du Game Boy (SUD = B, EST = A, SELECT, START), comme sur la page [**Game Boy**](../../consoles-de-jeu-portables/nintendo-consoles-de-jeu-portables/game-boy.md#controles), avec les options **INVERSER LES BOUTONS A/B/X/Y** et **REMAPPER SELECT SUR**.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (870).png" alt="" width="338"><figcaption></figcaption></figure></div>

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)). Mesen et BizHawk utilisent les raccourcis de RetroBat (voir la page [**Game Boy**](../../consoles-de-jeu-portables/nintendo-consoles-de-jeu-portables/game-boy.md)). Avec mGBA, seul HOTKEY + START (quitter) est configuré.

## Dossiers

<table><thead><tr><th width="341.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Cores libretro, Mesen, mGBA : sauvegardes des jeux</td><td><code>saves\sgb</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><p><code>saves\sgb\libretro.&#x3C;core></code></p><p>(ex. <code>saves\sgb\libretro.mgba</code>)</p></td></tr><tr><td>Mesen : sauvegardes instantanées</td><td><code>saves\sgb\mesen\SaveStates</code></td></tr><tr><td>mGBA : sauvegardes instantanées</td><td><code>saves\sgb\mgba\sstates</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\sgb\bizhawk</code></td></tr><tr><td>BIOS</td><td><code>bios</code> (copiés par RetroBat dans <code>emulators\mesen\Firmware</code> pour Mesen)</td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots\mesen</code></p><p><code>screenshots\mgba</code></p><p><code>screenshots\bizhawk\sgb</code></p></td></tr></tbody></table>

## Guides

### Émulation de la Super Nintendo

Le Super Game Boy est une cartouche Super Nintendo : certains jeux lui envoient des sons ou des programmes (le mode arcade de Space Invaders tourne entièrement sur la Super Nintendo). mesen-s, bsnes, Mesen et BizHawk (core BSNES) émulent la Super Nintendo et la vraie cartouche : ils reproduisent tout, avec `SGB1.sfc` ou `SGB2.sfc`. mgba, sameboy et gearboy reproduisent les bordures et les couleurs, sans la Super Nintendo.

### Super Game Boy ou Super Game Boy 2

<table><thead><tr><th width="194">Émulateur</th><th>Modèle</th></tr></thead><tbody><tr><td>core mesen-s</td><td>Super Game Boy 2 si <code>SGB2.sfc</code> est présent, sinon Super Game Boy.</td></tr><tr><td>core bsnes</td><td>Super Game Boy (<code>SGB1.sfc</code>), ou Super Game Boy 2 si seul <code>SGB2.sfc</code> est présent.</td></tr><tr><td>Mesen</td><td>Comme mesen-s ; <strong>ÉMULATION > UTILISER LE SGB2</strong> pour choisir.</td></tr><tr><td>core sameboy</td><td>Super Game Boy (ROM intégrée).</td></tr></tbody></table>

### Bordures

| Émulateur    | Option                                                            |
| ------------ | ----------------------------------------------------------------- |
| core mgba    | **RENDU VISUEL > UTILISER LES BORDURES SGB** (activé par défaut). |
| core gearboy | **RENDU VISUEL > UTILISER LES BORDURES SGB** (activé par défaut). |
| Mesen        | **RENDU VISUEL > MASQUER LES BORDURES SGB**.                      |

## Problèmes connus

<table><thead><tr><th width="350.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas avec bsnes</td><td>Ajoutez <code>SGB1.sfc</code> ou <code>SGB2.sfc</code> dans <code>bios</code>.</td></tr><tr><td>Mesen affiche « Super Gameboy firmware is missing »</td><td>Ajoutez <code>SGB1.sfc</code> ou <code>SGB2.sfc</code> dans <code>bios</code>.</td></tr><tr><td>Pas de bordure avec mesen-s, le jeu est en couleurs Game Boy Color</td><td>Ajoutez <code>SGB1.sfc</code> ou <code>SGB2.sfc</code> dans <code>bios</code>.</td></tr><tr><td>Un jeu Game Boy Color ne démarre pas</td><td>Les jeux réservés au Game Boy Color se rangent dans <code>roms\gbc</code>.</td></tr><tr><td>Le jeu n'a qu'une bordure simple</td><td>Le jeu n'est pas prévu pour le Super Game Boy : c'est normal.</td></tr></tbody></table>
