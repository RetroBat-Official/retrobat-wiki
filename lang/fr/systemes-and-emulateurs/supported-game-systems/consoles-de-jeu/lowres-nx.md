# Lowres NX

<div align="left"><figure><img src="../../../.gitbook/assets/image (895).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

**LowRes NX** est une console imaginaire (« fantasy console ») créée par Timo Kloss. Elle reprend les limites d'une console portable 8 bits (écran de 160 × 128 pixels, sprites, fonds en tuiles, son 4 voies) et se programme en BASIC. Les jeux et programmes, créés par la communauté, sont des fichiers texte `.nx`.

{% embed url="https://docs.libretro.com/library/lowres_nx/" %}

## En bref

<table><thead><tr><th width="300.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\lowresnx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.nx</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: lowresnx</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                       | Pour qui ?    | Points forts                                              | Limites                          |
| ------------------------------- | ------------- | --------------------------------------------------------- | -------------------------------- |
| **libretro: lowresnx** (défaut) | Tout le monde | Seul émulateur de la console. Manette, souris et clavier. | Pas de sauvegardes instantanées. |

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="99">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.nx</strong></td><td>Programme LowRes NX (code BASIC et données).</td></tr></tbody></table>

Les programmes se téléchargent sur le site de LowRes NX, rubrique [**Programs**](https://lowresnx.inutilis.com/programs.php).

## Contrôles

RetroBat configure automatiquement les manettes. La manette LowRes NX a une croix, deux boutons A et B, et un bouton de pause ; deux joueurs peuvent jouer.

<table><thead><tr><th width="262.75">Manette RetroBat</th><th>LowRes NX</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>EST</td><td>A</td></tr><tr><td>SUD</td><td>B</td></tr><tr><td>START</td><td>Pause</td></tr></tbody></table>

Les programmes conçus pour l'écran tactile se jouent à la souris (clic gauche). Ceux qui demandent du texte utilisent le clavier.

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="326.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes des programmes (<code>.srm</code>)</td><td><code>saves\lowresnx</code></td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="302.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le programme ne réagit pas à la manette</td><td>Il est prévu pour l'écran tactile ou le clavier : utilisez la souris ou le clavier.</td></tr></tbody></table>
