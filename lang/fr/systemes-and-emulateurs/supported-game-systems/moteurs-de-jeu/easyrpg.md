# EasyRPG

<div align="left"><figure><img src="../../../.gitbook/assets/image (935).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

**RPG Maker 2000** et **RPG Maker 2003** (ASCII et Enterbrain) sont des logiciels de création de jeux de rôle à la japonaise. Des milliers de jeux amateurs ont été faits avec eux, dont **Yume Nikki** et **Ib**.

**EasyRPG Player** est un moteur libre qui lance ces jeux sans RPG Maker. Dans RetroBat, il est utilisé sous forme de core libretro.

{% embed url="https://easyrpg.org/" %}

## En bref

<table><thead><tr><th width="302.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\easyrpg</code></td></tr><tr><td><strong>Extensions</strong></td><td>.easyrpg .lbd .7z .zip .rar .squashfs</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: easyrpg</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (RTP pour certains jeux, voir BIOS)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="169">Émulateur</th><th width="133.5">Pour qui ?</th><th width="272">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: easyrpg</strong> (défaut)</td><td>Tout le monde</td><td>Jeux RPG Maker 2000 et 2003, sauvegardes du jeu, avance rapide.</td><td>Pas de sauvegarde instantanée.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

Certains jeux n'incluent pas les graphismes et les sons standard de RPG Maker : ils demandent le **RTP** (Run Time Package) de la version utilisée pour les créer. Sans lui, le jeu affiche des images ou des sons manquants, ou un message d'erreur.

<table><thead><tr><th width="186.5">Dossier</th><th>Contenu</th></tr></thead><tbody><tr><td><code>bios\rtp\2000</code></td><td>RTP de RPG Maker 2000 (fichiers décompressés : dossiers <code>Backdrop</code>, <code>Battle</code>, <code>CharSet</code>…)</td></tr><tr><td><code>bios\rtp\2003</code></td><td>RTP de RPG Maker 2003</td></tr></tbody></table>

Les RTP se téléchargent sur le site d'EasyRPG, rubrique **RTP**. Beaucoup de jeux sont fournis complets et n'en ont pas besoin.

## Quel format de jeu ?

Un jeu RPG Maker est un **dossier** qui contient `RPG_RT.ldb`, `RPG_RT.lmt`, des fichiers `Map*.lmu` et des sous-dossiers (`CharSet`, `Music`…).

<table><thead><tr><th width="172.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.easyrpg</strong></td><td>Le dossier du jeu, renommé avec l'extension <code>.easyrpg</code> (voir Guides).</td></tr><tr><td><strong>.zip</strong></td><td>Le dossier du jeu compressé en zip.</td></tr></tbody></table>

Les jeux en `.7z`, `.rar` et `.squashfs` ne se lancent pas avec ce core : décompressez-les, puis renommez le dossier en `.easyrpg`.

## Contrôles

RetroBat configure automatiquement les manettes.

<table><thead><tr><th width="310.25">Manette RetroBat</th><th>EasyRPG</th></tr></thead><tbody><tr><td>Croix directionnelle / stick gauche</td><td>Déplacement</td></tr><tr><td>EST</td><td>Valider, parler</td></tr><tr><td>SUD</td><td>Annuler, ouvrir le menu</td></tr><tr><td>NORD</td><td>Annuler, ouvrir le menu</td></tr><tr><td>OUEST</td><td>Maj (Shift)</td></tr><tr><td>START</td><td>Réglages d'EasyRPG</td></tr><tr><td>SELECT</td><td>Réinitialiser le jeu (retour à l'écran titre)</td></tr><tr><td>R2</td><td>Avance rapide</td></tr><tr><td>Stick droit</td><td>Touches 1 à 9 du pavé numérique</td></tr><tr><td>L3 / R3</td><td>Touches 0 / 5 du pavé numérique</td></tr><tr><td>L1, R1, L2</td><td>Fonctions de test (seulement si le jeu est en mode test)</td></tr></tbody></table>

Attention : **SELECT** seul réinitialise le jeu sans demander de confirmation. Sauvegardez avant d'y toucher.

Le menu de réglages (**START**) règle l'image, le son et les touches d'EasyRPG.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="300.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Réglages d'EasyRPG</td><td><code>bios\easyrpg-player\config.ini</code></td></tr><tr><td>RTP</td><td><code>bios\rtp\2000</code>, <code>bios\rtp\2003</code></td></tr><tr><td>Sauvegardes du jeu (<code>Save01.lsd</code>…)</td><td>Dans le dossier du jeu ; pour un jeu en <code>.zip</code>, dans un dossier créé à côté de l'archive</td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Ajouter un jeu

1. Copiez le dossier du jeu dans `roms\easyrpg`.
2. Renommez le dossier en ajoutant `.easyrpg` à la fin de son nom : `Yume Nikki` devient `Yume Nikki.easyrpg`.
3. Mettez à jour la liste des jeux.

EmulationStation affiche le dossier comme un seul jeu.

<div align="left"><figure><img src="../../../.gitbook/assets/image (936).png" alt=""><figcaption></figcaption></figure></div>

## Problèmes connus

| Problème                                               | Solution                                                                                  |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Images ou sons manquants, message sur le RTP           | Installez le RTP de la bonne version dans `bios\rtp\2000` ou `bios\rtp\2003` (voir BIOS). |
| Le jeu en `.7z`, `.rar` ou `.squashfs` ne se lance pas | Décompressez-le et renommez le dossier en `.easyrpg`, ou compressez-le en `.zip`.         |
| Le jeu est revenu à l'écran titre                      | **SELECT** réinitialise le jeu.                                                           |
