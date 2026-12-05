---
description: NEC
---

# PC-FX

<div align="left"><figure><img src="../../../../.gitbook/assets/image (843).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

La **PC-FX** est la console 32 bits de NEC, successeur de la PC Engine, sortie au Japon uniquement en décembre 1994. En forme de tour de PC et équipée d'un lecteur CD, elle mise sur la vidéo plein écran de grande qualité plutôt que sur la 3D, au moment où sortent la PlayStation et la Saturn.

Sa ludothèque compte 62 jeux, tous en japonais : surtout des jeux d'aventure et de stratégie tirés d'animés, des visual novels et quelques jeux d'action, comme **Battle Heat**, **Kishin Dōji Zenki FX: Vajra Fight**, **Chip-chan Kick!**, **Team Innocent** ou **Der Langrisser FX**. La production s'arrête en 1998.

Sa manette reprend celle de la PC Engine à 6 boutons, avec deux interrupteurs **MODE** à deux positions (A et B) qui changent la fonction des boutons dans certains jeux.

{% embed url="https://fr.wikipedia.org/wiki/PC-FX" %}

## En bref

<table><thead><tr><th width="282.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\pcfx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.cue .ccd .m3u .toc .chd</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mednafen_pcfx</td></tr><tr><td><strong>BIOS</strong></td><td><code>pcfx.rom</code> obligatoire</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>core libretro, BizHawk ; Mednafen par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>core libretro, BizHawk</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>core libretro</td></tr><tr><td><strong>BIOS optionnels</strong></td><td><code>fx-scsi.rom</code> (inutile pour jouer)</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                             | Pour qui ?               | Points forts                                                                                                   | Limites                                                                           |
| ------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **libretro: mednafen\_pcfx** (défaut) | Tout le monde            | Beetle PC-FX, la version libretro de l'émulation PC-FX de Mednafen : souris, RetroAchievements, jeu en réseau. | —                                                                                 |
| **mednafen** (autonome)               | Utilisateurs de Mednafen | Même émulation, avec le choix de la position des interrupteurs MODE et le multitap (expérimental).             | Pas de `.chd`. Pas de RetroAchievements. Sauvegardes instantanées par raccourcis. |
| **bizhawk: PCFX**                     | Utilisateurs de BizHawk  | Émulation de Mednafen dans BizHawk, RetroAchievements, sauvegardes instantanées dans le menu de RetroBat.      | Pas de `.chd`.                                                                    |

**En cas de doute, gardez libretro: mednafen\_pcfx.**

## BIOS

Placez le BIOS dans `bios`.

<table><thead><tr><th width="148.25">Fichier</th><th>Description</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>pcfx.rom</code></td><td>BIOS de la PC-FX, version 1.00. <strong>Obligatoire</strong>, contrôlé par RetroBat (md5 <code>08e36edbea28a017f79f8d4f7ff9b6d7</code>).</td><td>Tous les émulateurs</td></tr><tr><td><code>fx-scsi.rom</code></td><td>ROM du contrôleur FX-SCSI. Inutile pour jouer (réservée aux développeurs dans Mednafen) ; contrôlée par RetroBat comme optionnelle.</td><td>—</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="187.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.chd</strong></td><td>Un seul fichier compressé : le format conseillé. Pas avec Mednafen autonome ni BizHawk.</td></tr><tr><td><strong>.cue</strong> + <strong>.bin</strong></td><td>Image du disque avec ses pistes. Lue par tous les émulateurs. Lancez le <code>.cue</code>.</td></tr><tr><td><strong>.ccd</strong> + <strong>.img</strong></td><td>Image CloneCD.</td></tr><tr><td><strong>.toc</strong></td><td>Image cdrdao.</td></tr><tr><td><strong>.m3u</strong></td><td>Liste des disques d'un jeu sur plusieurs CD.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes pour tous les émulateurs, jusqu'à 2 joueurs.

<table><thead><tr><th width="247.75">Manette RetroBat</th><th>PC-FX</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix directionnelle</td></tr><tr><td>EST</td><td>I</td></tr><tr><td>SUD</td><td>II</td></tr><tr><td>NORD</td><td>III</td></tr><tr><td>OUEST</td><td>IV</td></tr><tr><td>L1</td><td>V</td></tr><tr><td>R1</td><td>VI</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>RUN</td></tr><tr><td>L2 / R2</td><td>Interrupteurs MODE 1 / MODE 2 (core libretro, Mednafen)</td></tr><tr><td>Stick droit</td><td>Interrupteurs MODE (BizHawk) : gauche / droite = MODE 1 en A / B, haut / bas = MODE 2 en A / B</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (844).png" alt="" width="338"><figcaption></figcaption></figure></div>

Avec le core libretro, **CONTRÔLES > TYPE DE CONTRÔLEUR JOUEUR 1** (ou **JOUEUR 2**) **> SOURIS** branche la souris PC-FX, utilisée par quelques jeux.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

Mednafen et BizHawk utilisent les raccourcis de RetroBat :

<table><thead><tr><th width="248.5">Action</th><th width="204.5">Manette</th><th>Clavier</th></tr></thead><tbody><tr><td>Quitter</td><td>HOTKEY + START</td><td><code>Échap</code></td></tr><tr><td>Pause</td><td>HOTKEY + SUD</td><td><code>P</code></td></tr><tr><td>Sauvegarde instantanée</td><td>HOTKEY + OUEST</td><td><code>F2</code></td></tr><tr><td>Chargement</td><td>HOTKEY + NORD</td><td><code>F4</code></td></tr><tr><td>Emplacement précédent / suivant</td><td>HOTKEY + Bas / Haut</td><td><code>F6</code> / <code>F7</code></td></tr><tr><td>Rembobiner (si activé)</td><td>HOTKEY + Gauche</td><td><code>Retour arrière</code></td></tr><tr><td>Avance rapide (maintenir)</td><td>HOTKEY + Droite</td><td><code>L</code></td></tr><tr><td>Capture d'écran</td><td>HOTKEY + R3</td><td><code>F8</code></td></tr><tr><td>Plein écran</td><td>HOTKEY + L3</td><td><code>F</code></td></tr></tbody></table>

Mednafen a deux raccourcis de plus pour les jeux sur plusieurs CD : HOTKEY + L1 (`F11`) éjecte ou insère le disque, HOTKEY + R2 (`F10`) choisit le disque suivant.

## Dossiers

<table><thead><tr><th width="366.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Core libretro, Mednafen : sauvegardes des jeux</td><td><code>saves\pcfx</code></td></tr><tr><td>Core libretro : sauvegardes instantanées</td><td><code>saves\pcfx\libretro.mednafen_pcfx</code></td></tr><tr><td>Mednafen : sauvegardes instantanées</td><td><code>saves\pcfx\mednafen\sstates</code></td></tr><tr><td>BizHawk : sauvegardes des jeux</td><td><code>saves\pcfx\bizhawk</code></td></tr><tr><td>BizHawk : sauvegardes instantanées</td><td><code>saves\pcfx\bizhawk\sstates\PCFX</code></td></tr><tr><td>Codes de triche</td><td><p><code>cheats\mednafen</code> (Mednafen)</p><p><code>cheats\bizhawk\pcfx</code> (BizHawk)</p></td></tr><tr><td>Captures d'écran</td><td><p><code>screenshots\mednafen</code></p><p><code>screenshots\bizhawk\pcfx</code></p></td></tr></tbody></table>

## Guides

### Interrupteurs MODE

La manette PC-FX a deux interrupteurs, **MODE 1** et **MODE 2**, chacun en position A ou B. Quelques jeux s'en servent pour changer la fonction des boutons.

* Core libretro : L2 bascule MODE 1, R2 bascule MODE 2.
* Mednafen : L2 et R2 basculent les interrupteurs ; **CONTRÔLES > VALEUR DU MODE 1** et **VALEUR DU MODE 2** choisissent leur position au démarrage (A par défaut).
* BizHawk : stick droit (voir [**Contrôles**](pc-fx.md#controles)).

### Autres options utiles

<table><thead><tr><th width="139.5">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>core libretro</td><td><strong>VIDÉO > DÉSACTIVER LA LIMITE DE SPRITES</strong></td><td>Supprime les clignotements quand beaucoup d'objets sont à l'écran.</td></tr><tr><td>Mednafen</td><td><strong>ÉMULATION > MODE D'ÉMULATION DU CPU</strong></td><td><strong>RAPIDE</strong> ou <strong>PRÉCIS</strong>. Par défaut, Mednafen choisit seul.</td></tr><tr><td>Mednafen</td><td><strong>CONTRÔLES > ADAPTATEUR MULTIJOUEURS</strong></td><td>Multitap expérimental (jamais sorti) : <strong>PORT 1</strong>, <strong>PORT 2</strong> ou <strong>DANS CHAQUE PORT</strong>.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="285.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas</td><td><code>pcfx.rom</code> manque dans <code>bios</code>.</td></tr><tr><td>Un <code>.chd</code> ne se lance pas</td><td>Mednafen autonome et BizHawk ne lisent pas le <code>.chd</code> : utilisez le core libretro ou le <code>.cue</code> + <code>.bin</code>.</td></tr><tr><td>Les boutons ne font pas la même action que d'habitude</td><td>Un interrupteur MODE a changé de position : voir <a href="pc-fx.md#interrupteurs-mode"><strong>Interrupteurs MODE</strong></a>.</td></tr></tbody></table>
