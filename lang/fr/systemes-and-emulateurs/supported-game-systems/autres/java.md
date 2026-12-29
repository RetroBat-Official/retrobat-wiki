---
description: J2ME
---

# Java ME

<div align="left"><figure><img src="../../../.gitbook/assets/image (949).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

**Java ME** (ou **J2ME**, Java 2 Micro Edition), lancé par Sun en 2001, a été la plateforme des jeux pour téléphones portables avant les smartphones. Nokia, Sony Ericsson, Motorola, Samsung, Siemens… : des milliers de jeux, souvent adaptés de licences célèbres, se jouaient avec le pavé numérique du téléphone.

RetroBat lance ces jeux avec **FreeJ2ME-Plus**, un émulateur Java ME en core libretro. Il fait tourner le jeu dans Java, en arrière-plan : **Java doit être installé** sur l'ordinateur.

{% embed url="https://fr.wikipedia.org/wiki/Java_ME" %}

## En bref

<table><thead><tr><th width="286.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\j2me</code></td></tr><tr><td><strong>Extensions</strong></td><td>.jar</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: freej2me</td></tr><tr><td><strong>BIOS</strong></td><td><code>freej2me-lr.jar</code> (fourni avec RetroBat) ; Java à installer</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="141.5">Émulateur</th><th width="133.75">Pour qui ?</th><th width="271">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: freej2me</strong> (défaut)</td><td>Tout le monde</td><td>Seul émulateur Java ME de RetroBat. Résolution de l'écran du téléphone réglable.</td><td>Demande Java. Pas de sauvegarde instantanée.</td></tr></tbody></table>

## Prérequis : installer Java

FreeJ2ME-Plus a besoin de Java (version 8 ou plus récente), qui n'est pas fourni avec RetroBat.

1. Téléchargez **Temurin JRE** (Windows, x64, fichier `.msi`) sur le site Adoptium.
2. Lancez l'installation en laissant l'option **Add to PATH** activée.
3. Redémarrez RetroBat.

{% embed url="https://adoptium.net/fr/temurin/releases/?package=jre&os=windows&arch=x64" %}

Sans Java, le jeu ne démarre pas et RetroBat revient à la liste des jeux.

## BIOS

<table><thead><tr><th width="160.75">Fichier</th><th width="76.5">Dossier</th><th width="315">md5</th><th>Rôle</th></tr></thead><tbody><tr><td><code>freej2me-lr.jar</code></td><td><code>bios</code></td><td>a6f31483d1da4558cc19025e21f95c1d</td><td>Programme Java de FreeJ2ME-Plus. Fourni avec RetroBat, contrôlé par la vérification des BIOS.</td></tr></tbody></table>

Ne remplacez pas ce fichier par une autre version : il doit correspondre au core livré.

## Quel format de jeu ?

<table><thead><tr><th width="205.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.jar</strong></td><td>Le jeu Java ME.</td></tr></tbody></table>

Certains jeux sont livrés avec un fichier `.jad` : seul le `.jar` est utile.

## Contrôles

RetroBat configure automatiquement la manette. Les boutons reproduisent les touches d'un téléphone.

<table><thead><tr><th width="266.5">Manette RetroBat</th><th>Téléphone</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Directions</td></tr><tr><td>Stick gauche</td><td>2 / 4 / 6 / 8</td></tr><tr><td>OUEST</td><td>OK (touche centrale, « Fire »)</td></tr><tr><td>SUD</td><td>7</td></tr><tr><td>EST</td><td>9</td></tr><tr><td>NORD</td><td>0</td></tr><tr><td>L1 / R1</td><td>1 / 3</td></tr><tr><td>L2 / R2</td><td>* / #</td></tr><tr><td>L3</td><td>5</td></tr><tr><td>R3</td><td>Effacer (CLR)</td></tr><tr><td>SELECT</td><td>Touche écran gauche</td></tr><tr><td>START</td><td>Touche écran droite</td></tr><tr><td>Stick droit, souris</td><td>Pointeur (téléphones à écran tactile)</td></tr></tbody></table>

Les touches écran gauche et droite valident les choix affichés en bas de l'écran du jeu (Menu, OK, Retour…).

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Options utiles

Dans les options avancées du système ou du jeu :

* **RÉSOLUTION INTERNE DU JEU** : taille de l'écran du téléphone (240x320 par défaut). Chaque jeu est fait pour une taille : réglez-la pour le jeu s'il est coupé ou entouré de noir.
* **VIDÉO > ROTATION DE L'ÉCRAN** : pour les jeux prévus pour un téléphone tenu à l'horizontale.
* **CONTRÔLES > UTILISER L'ANALOGIQUE COMME PAVÉ COMPLET** : le stick gauche donne aussi 1, 3, 7 et 9 en diagonale ; SUD, EST, L1 et R1 ne servent alors plus.

## Dossiers

<table><thead><tr><th width="269">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes des jeux</td><td><code>saves\j2me\freej2me\rms</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Problèmes connus

| Problème                                                  | Solution                                                                                                                                                                |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Retour immédiat à la liste des jeux                       | Java n'est pas installé, ou pas dans le PATH : installez-le (voir [Prérequis](java.md#prerequis-installer-java)) en laissant **Add to PATH**, puis redémarrez RetroBat. |
| Image coupée ou bordée de noir                            | Réglez **RÉSOLUTION INTERNE DU JEU** pour ce jeu (176x208, 240x320, 128x160…).                                                                                          |
| Le jeu demande d'appuyer sur une touche qui ne marche pas | Les jeux utilisent souvent les touches écran : essayez SELECT et START, puis la touche OK (OUEST).                                                                      |
