---
description: Adobe
---

# Flash

<div align="left"><figure><img src="../../../.gitbook/assets/image (941).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

**Flash** (Macromedia, puis Adobe) a servi pendant plus de vingt ans à créer des animations et des jeux pour les navigateurs web. Des milliers de jeux Flash ont été publiés sur des sites comme Newgrounds ou Kongregate. Adobe a arrêté Flash Player fin 2020 : ces jeux, des fichiers `.swf`, ne se lancent plus dans les navigateurs.

RetroBat les lance avec deux programmes : **ArcadeFlashWeb**, qui lit les jeux Flash sans installer Flash Player, et **Ruffle**, un émulateur de Flash libre.

{% embed url="https://fr.wikipedia.org/wiki/Adobe_Flash" %}

{% embed url="https://ruffle.rs/" %}

## En bref

<table><thead><tr><th width="289"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\flash</code></td></tr><tr><td><strong>Extensions</strong></td><td>.swf</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>arcadeflashweb</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (clavier et souris ; manette avec pad2key)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="154">Émulateur</th><th width="162.25">Pour qui ?</th><th width="266.25">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>arcadeflashweb</strong> (défaut)</td><td>Tout le monde</td><td>Lance la plupart des jeux Flash, anciens comme récents. Sauvegardes et captures dans les dossiers de RetroBat.</td><td>Prévu pour Windows 7 à 10.</td></tr><tr><td><strong>ruffle</strong></td><td>Jeux anciens, ou si arcadeflashweb ne marche pas</td><td>Émulateur libre et à jour. Très bon avec les jeux anciens (ActionScript 1 et 2). Options de qualité d'image.</td><td>Une partie des jeux récents (ActionScript 3) ne marche pas encore.</td></tr></tbody></table>

**En cas de doute, gardez arcadeflashweb**, et essayez **ruffle** pour un jeu qui ne marche pas.

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="230.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.swf</strong></td><td>Le jeu Flash.</td></tr></tbody></table>

La plupart des jeux tiennent dans un seul fichier `.swf`. Un jeu qui charge d'autres fichiers, ou qui demande une connexion à son site d'origine (scores en ligne, publicité obligatoire), peut ne pas démarrer.

## Contrôles

Les jeux Flash se jouent au clavier et à la souris. Pour jouer à la manette, utilisez [**pad2key**](../../../controleurs/pad2key.md) : il transforme les boutons de la manette en touches du clavier, réglables pour le système ou pour chaque jeu.

### Raccourcis

<table><thead><tr><th width="270.25">Action</th><th>Manette</th></tr></thead><tbody><tr><td>Quitter le jeu</td><td>HOTKEY + START</td></tr></tbody></table>

## Options utiles

Dans les options avancées du système ou du jeu :

* **VIDÉO > RÉSOLUTION DE L'ÉCRAN**, **FORCER PLEIN ÉCRAN** : les deux émulateurs.
* **VIDÉO > INDEX DE L'ÉCRAN** : écran utilisé (ruffle).
* **RENDU VISUEL > QUALITÉ VIDÉO** (ruffle) : de FAIBLE à 16x AA ; HAUTE par défaut.
* **PILOTES > VIDÉO** (ruffle) : VULKAN ou DIRECTX 12, à essayer en cas d'écran noir.
* **INTERFACE UTILISATEUR > AFFICHER L'INTERFACE DE L'ÉMULATEUR** (ruffle) : fenêtre agrandie avec le menu de Ruffle, au lieu du plein écran.

## Dossiers

<table><thead><tr><th width="295.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes (arcadeflashweb)</td><td><code>saves\flash</code></td></tr><tr><td>Sauvegardes (ruffle)</td><td><code>%LOCALAPPDATA%\ruffle\SharedObjects</code></td></tr><tr><td>Captures d'écran (arcadeflashweb)</td><td><code>screenshots</code></td></tr></tbody></table>

Pour ouvrir `%LOCALAPPDATA%`, tapez-le dans la barre d'adresse de l'Explorateur Windows.

## Problèmes connus

<table><thead><tr><th width="332.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Écran blanc ou noir, le jeu ne démarre pas</td><td>Essayez l'autre émulateur. Avec ruffle, changez aussi <strong>PILOTES > VIDÉO</strong>.</td></tr><tr><td>Le jeu attend un clic pour démarrer</td><td>Normal pour beaucoup de jeux Flash : cliquez dans l'image avec la souris.</td></tr><tr><td>La manette ne fait rien</td><td>Les jeux Flash ne lisent pas la manette : utilisez <a href="../../../controleurs/pad2key.md">pad2key</a>.</td></tr><tr><td>La progression est perdue en changeant d'émulateur</td><td>Chaque émulateur garde ses propres sauvegardes (voir <a href="flash.md#dossiers">Dossiers</a>).</td></tr></tbody></table>
