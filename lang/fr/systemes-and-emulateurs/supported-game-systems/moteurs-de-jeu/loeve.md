# Löve

<div align="left"><figure><img src="../../../.gitbook/assets/image (937).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

**LÖVE** (ou Love2D) est un moteur libre pour créer des jeux 2D, sorti en 2008. Les jeux s'écrivent en **Lua**, un langage simple, ce qui en fait un outil prisé des débutants et des concours de création de jeux (game jams). Des jeux commerciaux l'utilisent aussi, comme **Balatro** ou Mari0.

Un jeu LÖVE est un ensemble de fichiers Lua et de ressources, souvent réunis dans une archive `.love`. Dans RetroBat, ces jeux se lancent avec LÖVE lui-même.

{% embed url="https://love2d.org/" %}

{% embed url="https://fr.wikipedia.org/wiki/L%C3%96VE" %}

## En bref

<table><thead><tr><th width="290.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\love</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .lua .love .lutro .exe</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>love</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (le jeu gère lui-même la manette)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="129">Émulateur</th><th width="135.25">Pour qui ?</th><th width="204.75">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>love</strong> (défaut)</td><td>Tout le monde</td><td>Le moteur LÖVE officiel.</td><td>Un jeu fait pour une autre version de LÖVE peut ne pas marcher.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="134">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.love</strong></td><td>Le jeu, dans une archive zip renommée en <code>.love</code>. Format habituel des jeux LÖVE.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Le jeu dans une archive. Le fichier <code>main.lua</code> doit être à la racine de l'archive.</td></tr><tr><td><strong>.exe</strong></td><td>Jeu « fusionné » : LÖVE et le jeu dans un seul programme. RetroBat le lance directement. Laissez-le dans son dossier, avec ses fichiers <code>.dll</code>.</td></tr></tbody></table>

Les fichiers `.lua` seuls et les jeux Lutro (`.lutro`) ne se lancent pas avec LÖVE. Les jeux Lutro ont leur propre système, [**Lutro**](lutro.md).

## Contrôles

RetroBat ne configure pas les manettes : chaque jeu LÖVE lit lui-même la manette et le clavier, et choisit ses touches. Les manettes courantes (Xbox, PlayStation…) sont reconnues par la plupart des jeux.

**HOTKEY + START** ne ferme pas LÖVE. Pour quitter, utilisez le menu du jeu, **ALT + F4** au clavier, ou ouvrez le [**Game Control Center**](../../../navigation/game-control-center.md) (**HOTKEY + EST**) et choisissez **Terminer l'émulation**.

## Dossiers

<table><thead><tr><th width="339">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes des jeux <code>.love</code>, <code>.zip</code>, <code>.7z</code></td><td><code>%APPDATA%\LOVE\&#x3C;nom du jeu></code></td></tr><tr><td>Sauvegardes des jeux <code>.exe</code></td><td><code>%APPDATA%\&#x3C;nom du jeu></code></td></tr></tbody></table>

Pour ouvrir `%APPDATA%`, tapez-le dans la barre d'adresse de l'Explorateur Windows.

## Problèmes connus

<table><thead><tr><th width="310.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Message « No code to run »</td><td>Le fichier <code>main.lua</code> n'est pas à la racine de l'archive : recompressez le contenu du dossier du jeu, pas le dossier lui-même.</td></tr><tr><td>Écran d'erreur bleu au lancement</td><td>Le jeu a été fait pour une autre version de LÖVE. Cherchez une version du jeu fournie en <code>.exe</code>, qui contient son propre LÖVE.</td></tr><tr><td>Le jeu ne se ferme pas avec HOTKEY + START</td><td>Quittez par le menu du jeu, <strong>ALT + F4</strong>, ou <strong>HOTKEY + EST</strong> puis <strong>Terminer l'émulation</strong>.</td></tr><tr><td>Un fichier <code>.lua</code> ou <code>.lutro</code> ne se lance pas</td><td>Ces formats ne sont pas lus par LÖVE (voir <a href="loeve.md#quel-format-de-jeu">Quel format de jeu ?</a>).</td></tr></tbody></table>
