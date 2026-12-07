---
description: NEC
---

# PC Engine CD-ROM/TurboGrafx-CD

<div align="left"><figure><img src="../../../../.gitbook/assets/image (838).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

Le **CD-ROM²** de NEC sort au Japon en décembre 1988 : c'est le premier lecteur CD pour une console de jeu. Il se branche sur la **PC Engine**, et son BIOS est sur une HuCard à insérer dans la console, la **System Card**. Le CD apporte des cinématiques, des voix et une musique de qualité CD.

Plusieurs générations se succèdent :

* **CD-ROM²** (1988) : System Cards 1.0 et 2.x ;
* **Super CD-ROM²** (1991) : System Card 3.0, avec plus de mémoire, demandée par la plupart des jeux ;
* **Arcade CD-ROM²** (1994) : Arcade Card, encore plus de mémoire, pour des adaptations de jeux Neo Geo (Art of Fighting, Fatal Fury Special, World Heroes 2…).

En Amérique du Nord, l'extension sort en 1989 sous le nom de **TurboGrafx-CD**. Les consoles PC Engine Duo et TurboDuo intègrent le lecteur. La ludothèque compte des classiques comme Ys Book I & II, Akumajō Dracula X: Chi no Rondo (Rondo of Blood), Gate of Thunder, Lords of Thunder, Snatcher ou Tengai Makyō II.

{% embed url="https://fr.wikipedia.org/wiki/PC-Engine" %}

## En bref

<table><thead><tr><th width="265.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\pcenginecd</code></td></tr><tr><td><strong>Extensions</strong></td><td>.pce .cue .ccd .iso .cso .img .bin .chd .m3u .zip .7z .squashfs</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mednafen_pce</td></tr><tr><td><strong>BIOS</strong></td><td><code>syscard3.pce</code> obligatoire (voir plus bas)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>cores libretro, BizHawk ; Mednafen, Mesen et ares par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>cores mednafen et geargrafx, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>cores libretro</td></tr><tr><td><strong>BIOS optionnels</strong></td><td><code>syscard1.pce</code>, <code>syscard2.pce</code>, <code>gexpress.pce</code>, <code>pce_scdsys.zip</code> (FBNeo)</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                                          | Pour qui ?               | Points forts                                                                                                                                                                         | Limites                                                                                           |
| -------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| **libretro: mednafen\_pce** (défaut)               | Tout le monde            | Beetle PCE, l'émulation complète de Mednafen : très précise, reconnaît seule les jeux Games Express, émule l'Arcade Card, choix de la System Card, RetroAchievements, jeu en réseau. | —                                                                                                 |
| **libretro: mednafen\_pce\_fast**                  | Petites configurations   | Version allégée de Beetle PCE, plus rapide.                                                                                                                                          | Moins précis. Jeux Games Express : choisir le BIOS à la main.                                     |
| **libretro: geargrafx**                            | Curieux                  | Émulateur récent et précis, avance rapide automatique pendant les chargements.                                                                                                       | Formats `.cue` et `.chd` seulement.                                                               |
| **libretro: fbneo**                                | Utilisateurs de FBNeo    | Mêmes réglages que les jeux d'arcade de FBNeo.                                                                                                                                       | Prise en charge du CD récente. BIOS `pce_scdsys.zip`. Formats `.cue`, `.ccd` et `.chd` seulement. |
| **mednafen** (autonome)                            | Utilisateurs de Mednafen | Même émulation que le core mednafen\_pce.                                                                                                                                            | Pas de `.chd`. Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                 |
| **mesen**                                          | Utilisateurs de Mesen    | Mesen 2 : émulation précise et outils de débogage.                                                                                                                                   | Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                                |
| **ares**                                           | Puristes                 | Émulation très précise, choisit seul la System Card demandée par le jeu.                                                                                                             | Un seul joueur. Pas de RetroAchievements. Sauvegardes instantanées par raccourcis.                |
| **bizhawk: HyperNyma**, **PCEHawk**, **TurboNyma** | Utilisateurs de BizHawk  | Émulation de Mednafen (HyperNyma, TurboNyma) ou core maison (PCEHawk). RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.                                         | Pas de `.chd`.                                                                                    |

**En cas de doute, gardez libretro: mednafen\_pce.**

## BIOS

Les jeux CD ont besoin de la **System Card**. Placez les fichiers dans `bios`.

<table><thead><tr><th width="174.5">Fichier</th><th>Description</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>syscard3.pce</code></td><td>Super CD-ROM² System Card 3.0 (Japon). <strong>Obligatoire</strong>, contrôlé par RetroBat (md5 <code>38179df8f4ac870017db21ebcbf53114</code>).</td><td>Tous les émulateurs</td></tr><tr><td><code>syscard1.pce</code></td><td>System Card 1.0. Optionnel, contrôlé par RetroBat.</td><td>ares (jeux qui l'exigent), option BIOS des cores mednafen et geargrafx</td></tr><tr><td><code>syscard2.pce</code></td><td>System Card 2.x. Optionnel, contrôlé par RetroBat.</td><td>Option BIOS des cores mednafen et geargrafx</td></tr><tr><td><code>gexpress.pce</code></td><td>Carte Games Express. Optionnel, contrôlé par RetroBat.</td><td>Jeux Games Express</td></tr><tr><td><code>syscard2u.pce</code>, <code>syscard3u.pce</code></td><td>System Cards américaines (TurboGrafx-CD). Optionnels.</td><td>Option BIOS des cores mednafen_pce et mednafen_pce_fast</td></tr><tr><td><code>pce_scdsys.zip</code></td><td>Set FBNeo de la System Card 3.0. Optionnel, contrôlé par RetroBat. Également accepté dans <code>bios\fbneo</code>.</td><td>Core fbneo</td></tr></tbody></table>

Mesen lit ses BIOS dans son propre dossier : RetroBat y copie `syscard3.pce` et `gexpress.pce` au lancement. BizHawk reconnaît les fichiers par leur contenu.

Les jeux **Arcade CD-ROM²** n'ont pas besoin d'un autre fichier : la System Card 3.0 suffit, l'Arcade Card est émulée.

## Quel format de jeu ?

<table><thead><tr><th width="194">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.chd</strong></td><td>Un seul fichier compressé : le format conseillé. Pas avec Mednafen autonome ni BizHawk.</td></tr><tr><td><strong>.cue</strong> + <strong>.bin</strong></td><td>Image du disque avec ses pistes (données et audio). Lue par tous les émulateurs. Lancez le <code>.cue</code>.</td></tr><tr><td><strong>.ccd</strong> + <strong>.img</strong></td><td>Image CloneCD. Pas avec geargrafx.</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disques d'un jeu sur plusieurs CD. Pas avec geargrafx.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Archive d'un jeu. Préférez le <code>.chd</code>.</td></tr></tbody></table>

Les jeux sur HuCard se rangent dans `roms\pcengine`.

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs. Les contrôles sont les mêmes que sur PC Engine : manette 2 boutons, manette 6 boutons pour quelques jeux de combat, multitap pour jouer à plusieurs. Pour le détail, voir la page [**PC Engine**](pc-engine-turbografx-16.md).

<table><thead><tr><th width="259">Manette RetroBat</th><th>PC Engine</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix directionnelle</td></tr><tr><td>EST</td><td>I</td></tr><tr><td>SUD</td><td>II</td></tr><tr><td>OUEST</td><td>III (manette 6 boutons)</td></tr><tr><td>NORD</td><td>IV (manette 6 boutons)</td></tr><tr><td>L1</td><td>V (manette 6 boutons)</td></tr><tr><td>R1</td><td>VI (manette 6 boutons)</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>RUN</td></tr><tr><td>L2</td><td>Passage 2 / 6 boutons (cores mednafen, Mednafen) ; manette 2 boutons (BizHawk) ; turbo II marche / arrêt (core geargrafx)</td></tr><tr><td>R2</td><td>Manette 6 boutons (BizHawk) ; turbo I marche / arrêt (core geargrafx)</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (840).png" alt="" width="338"><figcaption></figcaption></figure></div>

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

Mednafen, Mesen, ares et BizHawk utilisent les raccourcis de RetroBat :

| Action                          | Manette             | Clavier          |
| ------------------------------- | ------------------- | ---------------- |
| Quitter                         | HOTKEY + START      | `Échap`          |
| Pause                           | HOTKEY + SUD        | `P`              |
| Sauvegarde instantanée          | HOTKEY + OUEST      | `F2`             |
| Chargement                      | HOTKEY + NORD       | `F4`             |
| Emplacement précédent / suivant | HOTKEY + Bas / Haut | `F6` / `F7`      |
| Rembobiner (si activé)          | HOTKEY + Gauche     | `Retour arrière` |
| Avance rapide (maintenir)       | HOTKEY + Droite     | `L`              |
| Capture d'écran                 | HOTKEY + R3         | `F8`             |
| Plein écran                     | HOTKEY + L3         | `F`              |

Mednafen a deux raccourcis de plus pour les jeux sur plusieurs CD : HOTKEY + L1 (`F11`) éjecte ou insère le disque, HOTKEY + R2 (`F10`) choisit le disque suivant.

## Dossiers

<table><thead><tr><th width="331.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>BIOS</td><td><code>bios</code> (Mesen : copie dans <code>emulators\mesen\Firmware</code>)</td></tr><tr><td>Cores libretro, Mednafen, Mesen : sauvegardes des jeux</td><td><code>saves\pcenginecd</code></td></tr><tr><td>Cores libretro : sauvegardes instantanées</td><td><p><code>saves\pcenginecd\libretro.&#x3C;core></code></p><p>(ex. <code>saves\pcenginecd\libretro.mednafen_pce</code>)</p></td></tr><tr><td>Mednafen : sauvegardes instantanées</td><td><code>saves\pcenginecd\mednafen\sstates</code></td></tr><tr><td>Mesen : sauvegardes instantanées</td><td><code>saves\pcenginecd\mesen\SaveStates</code></td></tr><tr><td>ares : sauvegardes des jeux et instantanées</td><td><code>saves\pcenginecd\ares</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\pcenginecd\bizhawk</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\pcenginecd\bizhawk\sstates\&#x3C;core></code></td></tr><tr><td>Codes de triche</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\bizhawk\pcenginecd</code> (BizHawk)</p></td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\mesen</code></p><p><code>screenshots\ares</code></p><p><code>screenshots\bizhawk\pcenginecd</code></p></td></tr></tbody></table>

## Guides

### Jeux Games Express

Les jeux Games Express sont des jeux non officiels sortis au Japon en 1993 et 1994. Ils demandent leur propre carte : placez `gexpress.pce` dans `bios`.

* Cores mednafen\_pce et geargrafx, Mednafen, Mesen, ares, BizHawk TurboNyma : le jeu est reconnu et la carte est choisie toute seule.
* Core mednafen\_pce\_fast : choisissez **ÉMULATION > BIOS > GAMES EXPRESS** pour ces jeux.
* BizHawk HyperNyma et PCEHawk : utilisez un autre émulateur.

### Jeux Arcade CD-ROM²

Ces jeux demandent la System Card 3.0 et l'Arcade Card. Gardez les réglages par défaut : l'Arcade Card est émulée par les cores mednafen, et geargrafx la reconnaît (**ÉMULATION > TYPE DE CD-ROM > AUTO**, ou **ARCADE CDROM** pour la forcer).

### Choisir la System Card

Par défaut, tous les émulateurs utilisent la System Card 3.0, qui lance presque tous les jeux. Pour en choisir une autre :

<table><thead><tr><th width="196.5">Émulateur</th><th>Option</th></tr></thead><tbody><tr><td>cores mednafen_pce, mednafen_pce_fast</td><td><strong>ÉMULATION > BIOS</strong> : <strong>GAMES EXPRESS</strong>, <strong>SYSTEM CARD 1</strong>, <strong>SYSTEM CARD 2</strong>, <strong>SYSTEM CARD 3</strong>, <strong>SYSTEM CARD 2 US</strong>, <strong>SYSTEM CARD 3 US</strong></td></tr><tr><td>core geargrafx</td><td><strong>ÉMULATION > BIOS CD-ROM</strong> : <strong>SYSTEM CARD 3</strong>, <strong>SYSTEM CARD 1</strong>, <strong>SYSTEM CARD 2</strong>, <strong>GAME EXPRESS</strong></td></tr><tr><td>ares</td><td>Choix automatique d'après le jeu</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (839).png" alt=""><figcaption></figcaption></figure></div>

### Autres options utiles

<table><thead><tr><th width="189.5">Émulateur</th><th width="276.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td>core mednafen_pce</td><td><strong>ÉMULATION > VITESSE DE LECTURE CD-ROM</strong></td><td>Chargements plus courts, mais certains jeux peuvent mal réagir.</td></tr><tr><td>core mednafen_pce</td><td><strong>ÉMULATION > METTRE EN CACHE L'IMAGE DISQUE</strong></td><td>Charge tout le disque en mémoire.</td></tr><tr><td>core geargrafx</td><td><strong>ÉMULATION > AVANCE RAPIDE PENDANT LE CHARGEMENT</strong></td><td>Tourne à vitesse maximale pendant les écrans de chargement fixes et silencieux.</td></tr><tr><td>cores mednafen</td><td><strong>AUDIO > VOLUME ADPCM</strong>, <strong>VOLUME CDDA</strong>, <strong>VOLUME PSG CD</strong></td><td>Équilibre des voix, de la musique CD et des sons de la console.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="299">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Un jeu ne démarre pas ou affiche un écran de la System Card</td><td><code>syscard3.pce</code> manque dans <code>bios</code>.</td></tr><tr><td>Mesen affiche « PCE CD firmware is missing (syscard3.pce) »</td><td><code>syscard3.pce</code> manque dans <code>bios</code>.</td></tr><tr><td>Un jeu Games Express reste sur un écran noir</td><td>Placez <code>gexpress.pce</code> dans <code>bios</code>. Avec mednafen_pce_fast, voir <a href="pc-engine-cd-rom-turbografx-cd.md#jeux-games-express"><strong>Jeux Games Express</strong></a>.</td></tr><tr><td>Un jeu demande l'Arcade Card</td><td>Gardez la System Card 3 et les réglages par défaut : voir <a href="pc-engine-cd-rom-turbografx-cd.md#jeux-arcade-cd-rom"><strong>Jeux Arcade CD-ROM²</strong></a>.</td></tr><tr><td>Un <code>.chd</code> ne se lance pas</td><td>Mednafen autonome et BizHawk ne lisent pas le <code>.chd</code> : utilisez un autre émulateur ou le <code>.cue</code> + <code>.bin</code>.</td></tr><tr><td>FBNeo ne lance pas le jeu</td><td><code>pce_scdsys.zip</code> manque dans <code>bios</code>, ou le jeu n'est pas en <code>.cue</code>, <code>.ccd</code> ou <code>.chd</code>.</td></tr><tr><td>Le joueur 2 ne répond pas</td><td>Le multitap est nécessaire : voir la page <a href="pc-engine-turbografx-16.md"><strong>PC Engine</strong></a>. ares n'émule qu'un joueur.</td></tr><tr><td>Cho Aniki fonctionne mal</td><td>Le jeu ne supporte pas le multitap, branché dès qu'une 2e manette est connectée : réglez <strong>CONTRÔLES > ACTIVER LE MULTITAP</strong> (core mednafen_pce) ou <strong>ADAPTATEUR MULTIJOUEURS</strong> (Mednafen) sur <strong>NON</strong>. Avec mednafen_pce_fast, utilisez un autre core.</td></tr></tbody></table>
