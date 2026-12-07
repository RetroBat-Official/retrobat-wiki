---
description: NEC
---

# SuperGrafx

<div align="left"><figure><img src="../../../../.gitbook/assets/image (841).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

La **SuperGrafx** est une version améliorée de la PC Engine, sortie par NEC au Japon en décembre 1989. Elle a un second processeur graphique et plus de mémoire, pour des jeux plus proches de l'arcade. Elle lit aussi toutes les HuCard et tous les CD de la PC Engine.

Faute de jeux, c'est un échec commercial : seuls cinq jeux lui sont réservés, **Battle Ace**, **Daimakaimura** (Ghouls 'n Ghosts), **Aldynes**, **Madō Ō Granzort** et **1941: Counter Attack**. **Darius Plus** et **Darius Alpha** fonctionnent sur les deux consoles, avec moins de clignotements sur SuperGrafx.

{% embed url="https://fr.wikipedia.org/wiki/SuperGrafX" %}

## En bref

<table><thead><tr><th width="287.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\supergrafx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.pce .sgx .zip .7z .fba</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mednafen_supergrafx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, BizHawk ; Mednafen, Mesen et ares par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores mednafen_supergrafx et geargrafx, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                                          | Pour qui ?               | Points forts                                                                                                                                  | Limites                                                                                                  |
| -------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **libretro: mednafen\_supergrafx** (défaut)        | Tout le monde            | Beetle SuperGrafx, l'émulation rapide de Mednafen avec la SuperGrafx : manette 6 boutons, souris, multitap, RetroAchievements, jeu en réseau. | —                                                                                                        |
| **libretro: geargrafx**                            | Curieux                  | Émulateur récent et précis : choix du modèle de console, manettes Avenue Pad 3 et 6, palettes de couleurs.                                    | —                                                                                                        |
| **libretro: fbneo**                                | Utilisateurs de FBNeo    | Mêmes réglages que les jeux d'arcade de FBNeo.                                                                                                | Jeux en `.zip` ou `.7z` nommés comme les sets SuperGrafx de FBNeo uniquement.                            |
| **mednafen** (autonome)                            | Utilisateurs de Mednafen | Émulation complète de Mednafen.                                                                                                               | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                                       |
| **mesen**                                          | Utilisateurs de Mesen    | Mesen 2 : émulation précise et outils de débogage.                                                                                            | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                                       |
| **ares**                                           | Puristes                 | Émulation très précise.                                                                                                                       | Un seul joueur. Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                       |
| **bizhawk: HyperNyma**, **PCEHawk**, **TurboNyma** | Utilisateurs de BizHawk  | Émulation de Mednafen (HyperNyma, TurboNyma) ou core maison (PCEHawk). RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.  | —                                                                                                        |
| **magicengine**                                    | Nostalgiques             | Émulateur PC Engine historique, rendu haute résolution et scanlines.                                                                          | Pas de RetroAchievements. Sauvegardes instantanées non gérées par RetroBat. Un seul raccourci : quitter. |

**En cas de doute, gardez libretro: mednafen\_supergrafx.**

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="214">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.sgx</strong>, <strong>.pce</strong></td><td>Image d'une HuCard SuperGrafx. Lue par tous les émulateurs, sauf FBNeo. Les jeux en <code>.pce</code> sont reconnus d'après leur contenu.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un jeu compressé (un jeu par archive).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong> (FBNeo)</td><td>FBNeo ne lit que les archives qui portent le nom de ses sets SuperGrafx (voir la liste des jeux de FBNeo).</td></tr></tbody></table>

Rangez les autres jeux PC Engine dans `roms\pcengine` : la SuperGrafx les lit, mais ils ont leur propre système.

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. La SuperGrafx utilise la manette de la PC Engine : une croix, deux boutons **I** et **II**, **SELECT** et **RUN**.

<table><thead><tr><th width="235.25">Manette RetroBat</th><th>SuperGrafx</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix directionnelle</td></tr><tr><td>EST</td><td>I</td></tr><tr><td>SUD</td><td>II</td></tr><tr><td>OUEST</td><td>III (manette 6 boutons)</td></tr><tr><td>NORD</td><td>IV (manette 6 boutons)</td></tr><tr><td>L1</td><td>V (manette 6 boutons)</td></tr><tr><td>R1</td><td>VI (manette 6 boutons)</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>RUN</td></tr><tr><td>L2</td><td>Passage 2 / 6 boutons (core mednafen_supergrafx, Mednafen) ; manette 2 boutons (BizHawk) ; turbo II marche / arrêt (core geargrafx)</td></tr><tr><td>R2</td><td>Manette 6 boutons (BizHawk) ; turbo I marche / arrêt (core geargrafx)</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (842).png" alt="" width="338"><figcaption></figcaption></figure></div>

La manette 6 boutons s'active avec **CONTRÔLES > UTILISER LA MANETTE 6 BOUTONS** (core mednafen\_supergrafx et ares), **CONTRÔLES > TYPE DE CONTRÔLEUR > AVENUE PAD 6** (core geargrafx) ou **CONTRÔLES > TYPE DE CONTRÔLEUR JOUEUR 1 > MANETTE 6 BOUTONS** (Mesen). Pour jouer à plusieurs, le multitap est branché comme sur PC Engine : voir la page [**PC Engine**](pc-engine-turbografx-16.md).

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

Mednafen, Mesen, ares et BizHawk utilisent les raccourcis de RetroBat :

<table><thead><tr><th width="256.25">Action</th><th width="207">Manette</th><th>Clavier</th></tr></thead><tbody><tr><td>Quitter</td><td>HOTKEY + START</td><td><code>Échap</code></td></tr><tr><td>Pause</td><td>HOTKEY + SUD</td><td><code>P</code></td></tr><tr><td>Sauvegarde instantanée</td><td>HOTKEY + OUEST</td><td><code>F2</code></td></tr><tr><td>Chargement</td><td>HOTKEY + NORD</td><td><code>F4</code></td></tr><tr><td>Emplacement précédent / suivant</td><td>HOTKEY + Bas / Haut</td><td><code>F6</code> / <code>F7</code></td></tr><tr><td>Rembobiner (si activé)</td><td>HOTKEY + Gauche</td><td><code>Retour arrière</code></td></tr><tr><td>Avance rapide (maintenir)</td><td>HOTKEY + Droite</td><td><code>L</code></td></tr><tr><td>Capture d'écran</td><td>HOTKEY + R3</td><td><code>F8</code></td></tr><tr><td>Plein écran</td><td>HOTKEY + L3</td><td><code>F</code></td></tr></tbody></table>

Avec MagicEngine, seul HOTKEY + START (ou `Échap`) est disponible, pour quitter.

## Dossiers

<table><thead><tr><th width="327.75">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Cores libretro, Mednafen, Mesen : sauvegardes des jeux</td><td><code>saves\supergrafx</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><p><code>saves\supergrafx\libretro.&#x3C;core></code></p><p>(ex. <code>saves\supergrafx\libretro.mednafen_supergrafx</code>)</p></td></tr><tr><td>Mednafen : sauvegardes instantanées</td><td><code>saves\supergrafx\mednafen\sstates</code></td></tr><tr><td>Mesen : sauvegardes instantanées</td><td><code>saves\supergrafx\mesen\SaveStates</code></td></tr><tr><td>ares : sauvegardes des jeux et instantanées</td><td><code>saves\supergrafx\ares</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\supergrafx\bizhawk</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\supergrafx\bizhawk\sstates\&#x3C;core></code></td></tr><tr><td>MagicEngine : sauvegardes</td><td><code>saves\supergrafx\magicengine</code></td></tr><tr><td>Codes de triche</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\bizhawk\supergrafx</code> (BizHawk)</p><p><code>cheats\magicengine\supergrafx</code> (MagicEngine)</p></td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\mesen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\bizhawk\supergrafx</code></p><p><code>screenshots\magicengine</code></p></td></tr></tbody></table>

## Guides

### Autres options utiles

<table><thead><tr><th width="212">Émulateur</th><th width="240.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td>core geargrafx, Mesen</td><td><strong>ÉMULATION > TYPE DE CONSOLE</strong></td><td>Par défaut, l'émulateur reconnaît les jeux SuperGrafx. <strong>SUPERGRAFX (JP)</strong> force la console si un jeu est lancé comme un jeu PC Engine.</td></tr><tr><td>core geargrafx</td><td><strong>RENDU VISUEL > PALETTE</strong></td><td><strong>STANDARD RGB</strong>, <strong>TURBOXRAY</strong> ou <strong>KITRINX</strong>.</td></tr><tr><td>core geargrafx, Mesen</td><td><strong>DÉSACTIVER LA LIMITE DE SPRITES</strong></td><td>Supprime les clignotements quand beaucoup d'objets sont à l'écran (geargrafx : <strong>ÉMULATION</strong>, Mesen : <strong>VIDÉO</strong>).</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="301.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Graphismes cassés ou clignotants</td><td>Le jeu est lancé comme un jeu PC Engine : renommez-le en <code>.sgx</code>, ou réglez <strong>ÉMULATION > TYPE DE CONSOLE</strong> sur <strong>SUPERGRAFX (JP)</strong> (geargrafx, Mesen).</td></tr><tr><td>Un jeu ne démarre pas avec FBNeo</td><td>FBNeo ne lit que les archives nommées comme ses sets SuperGrafx. Utilisez un autre core.</td></tr><tr><td>Le joueur 2 ne répond pas</td><td>Le multitap est nécessaire : voir la page <a href="pc-engine-turbografx-16.md"><strong>PC Engine</strong></a>. ares n'émule qu'un joueur.</td></tr></tbody></table>
