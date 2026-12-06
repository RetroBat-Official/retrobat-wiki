# OpenGOAL

<div align="left"><figure><img src="../../../.gitbook/assets/image (858).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

**Jak and Daxter** (Naughty Dog, PlayStation 2) est une série de jeux de plates-formes et d'action : **Jak and Daxter: The Precursor Legacy** (2001), **Jak II** (2003) et **Jak 3** (2004).

**OpenGOAL** est un portage PC des jeux, reconstruit à partir du code d'origine (écrit en langage GOAL) : haute résolution, écran large, 60 images par seconde.

Les jeux ne sont pas fournis : il faut l'image `.iso` de votre propre disque PlayStation 2.

{% embed url="https://opengoal.dev/" %}

## En bref

<table><thead><tr><th width="284"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\opengoal</code></td></tr><tr><td><strong>Extensions</strong></td><td>.opengoal</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>opengoal</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (image <code>.iso</code> du jeu à fournir)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (manette du joueur 1)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non : sauvegardes du jeu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr><tr><td><strong>Pistolets</strong></td><td>—</td></tr><tr><td><strong>Volants</strong></td><td>—</td></tr><tr><td><strong>BIOS optionnels</strong></td><td>—</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire. Il faut l'image `.iso` du jeu, que l'extracteur d'OpenGOAL convertit une fois pour toutes (voir [**Guides**](opengoal.md#extraire-un-jeu)).

## Quel format de jeu ?

Un fichier texte `.opengoal` placé dans `roms\opengoal` indique le jeu à lancer :

* `jak1` pour Jak and Daxter: The Precursor Legacy ;
* `jak2` pour Jak II ;
* `jak3` pour Jak 3.

<div align="left"><figure><img src="../../../.gitbook/assets/image (860).png" alt=""><figcaption></figcaption></figure></div>

## Contrôles

### Configuration automatique

RetroBat donne au jeu la manette du joueur 1 (les jeux se jouent seul) et masque les autres appareils. Les commandes sont celles d'une manette PlayStation 2, boutons à la même place.

### Raccourcis

<table><thead><tr><th width="241.5">Raccourci</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quitter</td></tr></tbody></table>

## Dossiers

<table><thead><tr><th width="289">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Fichiers de lancement</td><td><code>roms\opengoal</code></td></tr><tr><td>Jeux extraits</td><td><code>emulators\opengoal\data</code></td></tr><tr><td>Configuration et sauvegardes</td><td><code>emulators\opengoal\config</code></td></tr></tbody></table>

## Guides

### Installer l'émulateur

1. Téléchargez la dernière version pour Windows (`opengoal-windows-vX.X.X.zip`) :

{% embed url="https://github.com/open-goal/jak-project/releases" %}

2. Extrayez-la dans `emulators\opengoal` :

<div align="left"><figure><img src="../../../.gitbook/assets/image (859).png" alt=""><figcaption></figcaption></figure></div>

### Extraire un jeu

**Avec RetroBat (conseillé)** : dans les options avancées du jeu, **ÉMULATION > CHEMIN DE L'ISO JAK1** (ou JAK2, JAK3) indique l'image `.iso`. Au premier lancement, RetroBat lance l'extracteur ; l'extraction prend plusieurs minutes, puis le jeu démarre. L'image n'est plus utilisée ensuite.

**À la main** :

* créez un fichier texte `jakExtract.txt` dans le dossier de `extractor.exe` ;
* écrivez :

```
start extractor -g JEU "CHEMIN-VERS-L-ISO"
```

en remplaçant `JEU` par `jak1`, `jak2` ou `jak3`, et le chemin par celui de votre image, par exemple :

```
start extractor -g jak2 "C:\RetroBat\roms\ps2\Jak2.iso"
```

* changez l'extension en `.bat` et lancez le fichier.

### Options

* **ÉMULATION > LANGUE DU JEU**, **LANGUE DES SOUS-TITRES**, **INTERFACE UTILISATEUR > LANGUE DE L'INTERFACE** : une langue que le jeu n'a pas est ignorée.
* **ÉMULATION > FORCER LA RÉGION DU JEU**, **RAPPORT D'ASPECT** (dont 4:3 et 16:9 PS2).

## Problèmes connus

<table><thead><tr><th width="291.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>« … is not extracted yet »</td><td>Indiquez l'image dans <strong>CHEMIN DE L'ISO JAK1</strong> (ou JAK2, JAK3), ou extrayez le jeu à la main.</td></tr><tr><td>« extraction of … failed »</td><td>L'image n'est pas une version reconnue du jeu.</td></tr><tr><td>« Game not supported by engine »</td><td>Le fichier <code>.opengoal</code> doit contenir <code>jak1</code>, <code>jak2</code> ou <code>jak3</code>.</td></tr></tbody></table>
