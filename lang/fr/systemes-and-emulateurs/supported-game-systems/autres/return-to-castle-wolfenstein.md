---
description: RealRTCW
---

# Return To Castle Wolfenstein

<div align="left"><figure><img src="../../../.gitbook/assets/image (867).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

**Return to Castle Wolfenstein** (Gray Matter / id Software, 2001) est un jeu de tir à la première personne sur le moteur de Quake III.

RetroBat utilise **RealRTCW**, une version améliorée du jeu : écrans larges, haute résolution, nouvelles options et corrections.

Les fichiers du jeu ne sont pas fournis : utilisez ceux de votre propre exemplaire (Steam, GOG, CD).

{% embed url="https://github.com/wolfetplayer/RealRTCW" %}

## En bref

<table><thead><tr><th width="282.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\rtcw</code></td></tr><tr><td><strong>Extensions</strong></td><td>.rtcw</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>rtcw (RealRTCW)</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (fichiers du jeu et du moteur à fournir)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non : clavier et souris</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non : sauvegardes du jeu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr><tr><td><strong>Pistolets</strong></td><td>—</td></tr><tr><td><strong>Volants</strong></td><td>—</td></tr><tr><td><strong>BIOS optionnels</strong></td><td>—</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire. Il faut :

* les fichiers de votre jeu : `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3`, `sp_pak3.pk3`, `sp_pak4.pk3` ;
* les fichiers du moteur RealRTCW (pack ci-dessous), dont `z_zrealrtcw_ui.pk3`.

Tous vont dans `roms\rtcw\Main`. RetroBat vérifie ces fichiers et affiche le fichier manquant.

## Quel format de jeu ?

Un fichier `.rtcw` placé dans le dossier du jeu (`roms\rtcw\Main` pour le jeu de base) lance ce jeu. Le fichier peut être vide ; chaque ligne écrite est ajoutée à la ligne de commande (par exemple `+set g_gametype 0`).

Un mod se place dans son propre dossier de `roms\rtcw`, avec son fichier `.rtcw` : RetroBat lance le mod de ce dossier.

## Contrôles

Le jeu se joue au clavier et à la souris. RetroBat ne configure pas de manette.

### Raccourcis

<table><thead><tr><th width="282.75">Raccourci</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quitter</td></tr></tbody></table>

## Dossiers

<table><thead><tr><th width="239">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeu de base</td><td><code>roms\rtcw\Main</code></td></tr><tr><td>Mods</td><td><code>roms\rtcw\&#x3C;mod></code></td></tr><tr><td>Sauvegardes</td><td><code>roms\rtcw\&#x3C;dossier du jeu>\save</code> (copiées dans <code>saves\rtcw\&#x3C;dossier du jeu></code>)</td></tr><tr><td>Configuration</td><td><code>roms\rtcw\&#x3C;dossier du jeu>\realrtcwconfig.cfg</code></td></tr></tbody></table>

## Guides

### Installer le jeu

1. Copiez `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3`, `sp_pak3.pk3` et `sp_pak4.pk3` de votre jeu (dossier `Main`) dans `roms\rtcw\Main`.
2. Créez un fichier texte nommé `rtcw`, changez son extension en `.rtcw` et placez-le dans `roms\rtcw\Main`.
3. Téléchargez le pack des fichiers du moteur :

{% embed url="https://www.retrobat.org/repo/downloads/rtcw_pack.7z" %}

{% hint style="info" %}
Ce pack peut aussi être téléchargé depuis le **Téléchargement de contenu** de RetroBat.
{% endhint %}

4. Extrayez-le dans `roms\rtcw\Main`.

Le dossier `roms\rtcw\Main` contient alors :

<div align="left"><figure><img src="../../../.gitbook/assets/image (868).png" alt=""><figcaption></figcaption></figure></div>

### Options

* **RÉSOLUTION D'ÉCRAN** sur AUTOMATIQUE (NATIF) utilise la résolution de l'écran ; **RAPPORT D'ASPECT** passe en écran large.
* **INTERFACE UTILISATEUR > ACTIVER LES SOUS-TITRES** affiche les dialogues.

## Problèmes connus

<table><thead><tr><th width="364">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>« RealRTCW engine files not found in roms/rtcw/Main folder. »</td><td>Extrayez le pack du moteur dans <code>roms\rtcw\Main</code>.</td></tr><tr><td>« Missing file: … »</td><td>Copiez le fichier <code>.pk3</code> indiqué depuis votre jeu.</td></tr></tbody></table>
