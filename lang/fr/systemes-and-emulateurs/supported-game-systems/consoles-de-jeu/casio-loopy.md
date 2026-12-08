# Casio Loopy

<div align="left"><figure><img src="../../../.gitbook/assets/image (892).png" alt="" width="300"><figcaption></figcaption></figure></div>

## Présentation

La **Casio Loopy** (Casio, 1995) est une console 32 bits sortie uniquement au Japon et pensée pour un public féminin. Elle intègre une imprimante thermique qui imprime des autocollants à partir des images du jeu. Une dizaine de cartouches sont sorties, ainsi que l'accessoire Magical Shop qui capture des images depuis une source vidéo.

{% embed url="https://fr.wikipedia.org/wiki/Casio_Loopy" %}

## En bref

<table><thead><tr><th width="287.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\loopy</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>casloopy.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, tous les émulateurs</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="150.25">Émulateur</th><th width="138.25">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Menu RetroArch.</td><td>Pas de son ni d'imprimante, pas de sauvegardes instantanées.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Mêmes limites.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="135.25">Fichier</th><th width="157">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>casloopy.zip</code></td><td><code>bios</code></td><td><code>hd6437021.lsi302</code>, <code>hn62434fa.lsi352</code></td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>casloopy.xml</code></td><td><code>bios\mame\hash</code></td><td>Liste des cartouches de MAME</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="171.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Image de la cartouche.</td></tr><tr><td><strong>.zip</strong></td><td>Cartouche compressée, ou romset de la liste logicielle <code>casloopy</code> de MAME.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement les manettes.

<table><thead><tr><th width="262.75">Manette RetroBat</th><th>Casio Loopy</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>OUEST</td><td>A</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>EST</td><td>C</td></tr><tr><td>NORD</td><td>D</td></tr><tr><td>L1 / R1</td><td>L / R</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Problèmes connus

<table><thead><tr><th width="244">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Pas de son</td><td>Le son de la console n'est pas encore émulé par MAME.</td></tr><tr><td>Le jeu ne démarre pas</td><td><code>casloopy.zip</code> manque dans <code>bios</code>, ou il ne correspond pas à la version de MAME.</td></tr></tbody></table>
