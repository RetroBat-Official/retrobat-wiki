# Karaoke

## Présentation

Le système **Karaoké** lit les chansons au format **CD+G** : la musique dans un fichier `.mp3`, les paroles et les images dans un fichier `.cdg`. C'est le format des CD de karaoké des années 1980 à 2000, encore très utilisé. Les paroles s'affichent à l'écran et changent de couleur au rythme de la chanson.

RetroBat les lit avec **PocketCDG**, un core libretro.

{% embed url="https://docs.libretro.com/library/pocketcdg/" %}

## En bref

<table><thead><tr><th width="295.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\karaoke</code></td></tr><tr><td><strong>Extensions</strong></td><td>.cdg (avec le <code>.mp3</code> au même nom)</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: pocketcdg</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="174">Émulateur</th><th width="139">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: pocketcdg</strong> (défaut)</td><td>Tout le monde</td><td>Seul lecteur CD+G de RetroBat.</td><td>Pas d'avance ni de retour dans la chanson.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de chanson ?

<table><thead><tr><th width="122.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.cdg</strong></td><td>Paroles et images de la chanson. C'est le fichier affiché dans la liste.</td></tr><tr><td><strong>.mp3</strong></td><td>Musique de la chanson, au même nom que le <code>.cdg</code>, dans le même dossier.</td></tr></tbody></table>

Par exemple : `roms\karaoke\Ma chanson.cdg` et `roms\karaoke\Ma chanson.mp3`. Les chansons peuvent être rangées dans des sous-dossiers.

Les chansons vendues en `.zip` (un `.mp3` et un `.cdg`) doivent être décompressées.

## Contrôles

RetroBat configure automatiquement la manette. Le core n'utilise que deux boutons :

<table><thead><tr><th width="207.75">Manette RetroBat</th><th>Action</th></tr></thead><tbody><tr><td>SELECT</td><td>Pause / reprise</td></tr><tr><td>R1</td><td>Arrête la chanson et revient à la liste</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="250.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="296.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Retour immédiat à la liste</td><td>Le <code>.mp3</code> manque, ou son nom n'est pas exactement celui du <code>.cdg</code> (dans le même dossier) : sans lui, la chanson ne démarre pas.</td></tr><tr><td>La chanson n'apparaît pas dans la liste</td><td>Seuls les <code>.cdg</code> sont affichés : décompressez les <code>.zip</code> et vérifiez que le <code>.cdg</code> est bien là.</td></tr></tbody></table>
