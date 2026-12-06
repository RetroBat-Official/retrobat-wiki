---
description: Nintendo
---

# Pokémon Mini

<div align="left"><figure><img src="../../../../.gitbook/assets/image (866).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

Le **Pokémon Mini** est la plus petite console à cartouches de Nintendo, sortie en 2001. Son petit écran noir et blanc s'accompagne d'un vibreur, d'un capteur de secousses (il faut parfois secouer la console), d'une horloge et d'un port infrarouge pour jouer à deux.

Une dizaine de jeux sont sortis, tous sur le thème de Pokémon : Pokémon Party Mini (vendu avec la console), Pokémon Pinball Mini, Pokémon Puzzle Collection, Pokémon Zany Cards, Pokémon Race Mini, Pichu Bros. Mini, Togepi's Great Adventure, Pokémon Tetris…

{% embed url="https://fr.wikipedia.org/wiki/Pok%C3%A9mon_Mini" %}

## En bref

<table><thead><tr><th width="309"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\pokemini</code></td></tr><tr><td><strong>Extensions</strong></td><td>.min .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: pokemini</td></tr><tr><td><strong>BIOS</strong></td><td><code>bios.min</code> (facultatif)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Oui</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Oui</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

Un seul émulateur : le core **libretro: pokemini** (PokeMini). Il lit tous les jeux, reproduit le vibreur et les secousses, et gère les RetroAchievements.

## BIOS

<table><thead><tr><th width="154.5">Fichier</th><th width="176">Dossier</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>bios.min</code></td><td><code>bios</code></td><td>libretro: pokemini (facultatif)</td></tr></tbody></table>

Le core contient un BIOS libre qui suffit pour tous les jeux. Le vrai BIOS, `bios.min`, ajoute l'écran de démarrage de la console et le réglage de l'horloge.

RetroBat vérifie la présence de `bios.min` et le signale comme facultatif s'il manque.

## Quel format de jeu ?

Les jeux sont des fichiers `.min`, qui peuvent être compressés en `.zip` ou `.7z`.

## Contrôles

RetroBat configure automatiquement la manette.

<table><thead><tr><th width="307.75">Manette RetroBat</th><th>Pokémon Mini</th></tr></thead><tbody><tr><td>Croix directionnelle, stick gauche</td><td>Croix directionnelle</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>NORD</td><td>A en turbo</td></tr><tr><td>R1</td><td>C</td></tr><tr><td>L1</td><td>Secouer la console</td></tr><tr><td>SELECT</td><td>Bouton Power</td></tr></tbody></table>

Le bouton **C** ouvre le menu dans la plupart des jeux. Le bouton **Power** met en veille ou réveille la console. Quand un jeu demande de secouer la console, appuyez sur **L1**.

### Vibrations

**CONTRÔLES > RÉGLAGE DES VIBRATIONS** règle les vibrations de la manette et les tremblements de l'écran qui les remplacent. Par défaut, les deux sont actifs.

### Raccourcis

Le core utilise les raccourcis standards de RetroArch (voir la page [**Raccourcis**](../../../../navigation/hotkeys.md)).

## Dossiers

<table><thead><tr><th width="306.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux</td><td><code>roms\pokemini</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>Sauvegardes des jeux (<code>.eep</code>)</td><td><code>saves\pokemini</code></td></tr><tr><td>Sauvegardes instantanées</td><td><code>saves\pokemini\libretro.pokemini</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Affichage

L'écran du Pokémon Mini est petit (96 × 64 pixels) et rémanent : les images laissent une trace, et beaucoup de jeux s'en servent pour afficher du gris. Le core le reproduit.

<table><thead><tr><th width="331.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>RÉSOLUTION DE SORTIE</strong></td><td>Agrandit l'image dans le core (4X par défaut). La grille de l'écran LCD n'est dessinée qu'à partir de 2X.</td></tr><tr><td><strong>RENDU VISUEL > PALETTE DE COULEURS</strong></td><td>Couleurs de l'écran (vert, bleu, rouge, sépia…).</td></tr><tr><td><strong>RENDU VISUEL > LUMINOSITÉ LCD</strong>, <strong>CONTRASTE LCD</strong></td><td>Règlent l'écran, comme la molette de contraste de la console.</td></tr><tr><td><strong>VIDÉO > MODE 60HZ</strong></td><td>Activé par défaut. La console affiche 72 images par seconde : ce mode en saute une sur six pour éviter les déchirures sur un écran 60 Hz. Désactivez-le sur un écran 72 Hz ou plus.</td></tr><tr><td><strong>AUDIO > FILTRE AUDIO</strong></td><td>Adoucit le son aigu du haut-parleur.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="324">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>L'image laisse des traces</td><td>C'est l'effet de l'écran d'origine, reproduit par le core.</td></tr><tr><td>Le jeu demande de secouer la console</td><td>Appuyez sur <strong>L1</strong>.</td></tr><tr><td>L'écran tremble</td><td>Le core remplace ainsi les vibrations. Réglez <strong>RÉGLAGE DES VIBRATIONS</strong>.</td></tr></tbody></table>
