---
description: Acorn Computers
---

# Electron

<div align="left"><figure><img src="../../../../.gitbook/assets/image (932).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

L'**Electron** (Acorn Computers, 1983) est une version simplifiée et moins chère du BBC Micro, pensée pour la maison. Il reprend son processeur 6502, son BASIC et une bonne partie de ses jeux, mais n'a ni joystick ni lecteur de disquettes de série : ils s'ajoutent par des extensions (Plus 1, Plus 3). Il a eu beaucoup de jeux au Royaume-Uni, dont Elite, Repton ou Citadel.

{% embed url="https://fr.wikipedia.org/wiki/Acorn_Electron" %}

## En bref

<table><thead><tr><th width="270.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\electron</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>electron.zip</code>, <code>electron64.zip</code>, <code>electron_plus1.zip</code>, <code>electron_plus3.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (clavier)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="155.25">Émulateur</th><th width="155">Pour qui ?</th><th width="254.25">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Démarrage automatique des cassettes et disquettes. Sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="185.75">Fichier</th><th width="150.25">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>electron.zip</code></td><td><code>bios</code></td><td>ROM de l'Electron (système et BASIC)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>electron64.zip</code></td><td><code>bios</code></td><td>ROM de l'Electron avec extension mémoire 64 Ko (modèle par défaut)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>electron_plus3.zip</code></td><td><code>bios</code></td><td>ROM de l'extension Plus 3 (lecteur de disquettes)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>electron_plus1.zip</code></td><td><code>bios</code></td><td>ROM de l'extension Plus 1 (cartouches, joysticks)</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>electron_cass.xml</code>, <code>electron_cart.xml</code>, <code>electron_flop.xml</code></td><td><code>bios\mame\hash</code></td><td>Listes des cassettes, cartouches et disquettes de MAME (fournies avec RetroBat)</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

Le système n'accepte que des fichiers `.zip` ou `.7z`. RetroBat regarde le fichier qu'ils contiennent pour choisir le lecteur :

<table><thead><tr><th width="319">Contenu de l'archive</th><th>Lecteur</th></tr></thead><tbody><tr><td><strong>.uef</strong>, <strong>.csw</strong>, <strong>.wav</strong></td><td>Cassette</td></tr><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Cartouche</td></tr><tr><td>Image de disquette (<strong>.ssd</strong>, <strong>.adf</strong>…)</td><td>Disquette (extension Plus 3)</td></tr></tbody></table>

Les romsets des listes logicielles de MAME (`electron_cass`, `electron_cart`, `electron_flop`) marchent aussi. Pour un fichier mal reconnu, **ÉMULATION > FORCER LE TYPE DE MÉDIA** impose cassette, disquette ou cartouche.

## Contrôles

RetroBat ne configure pas de manette pour l'Electron : les jeux se jouent au **clavier** du PC.

* **libretro: mame** : activez **CONTRÔLES > FOCUS CLAVIER** pour que toutes les touches aillent à l'Electron, sans déclencher les raccourcis de RetroArch. La touche **Arrêt défil** active ou désactive ce mode en jeu.
* **mame64** : les touches de MAME (TAB, Échap, P…) restent actives par-dessus le clavier émulé. La touche **Arrêt défil** donne tout le clavier à l'Electron.

Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                   | Dossier                        |
| ----------------------------------------- | ------------------------------ |
| libretro: mame : sauvegardes instantanées | `saves\electron\libretro.mame` |
| MAME : sauvegardes instantanées           | `saves\mame\states`            |
| MAME : configuration des touches          | `saves\mame\cfg`               |

## Guides

### Démarrage des jeux

Par défaut, un script tape la commande de chargement : les cassettes et les disquettes démarrent toutes seules. Si un jeu ne démarre pas, **ÉMULATION > DÉMARRAGE AUTO (TENTATIVE)** propose une autre méthode : **DEPUIS LE FICHIER HASH** (commande lue dans la liste de MAME).

Pour un jeu particulier, un fichier `.autorun` à côté du jeu, au même nom, donne les touches à taper : ligne 1, les touches (`\n` pour Entrée) ; ligne 2 (facultative), le délai en secondes.

### Choisir le modèle

**ÉMULATION > MODÈLE DE MACHINE ÉMULÉE** : **ELECTRON 64** (avec extension mémoire 64 Ko, par défaut) ou **ELECTRON** (modèle d'origine).

## Problèmes connus

<table><thead><tr><th width="366.5">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Un fichier <code>.uef</code> ou <code>.ssd</code> n'apparaît pas</td><td>Le système n'accepte que les archives : compressez-le en <code>.zip</code>.</td></tr><tr><td>Le fichier est chargé dans le mauvais lecteur</td><td>Réglez <strong>FORCER LE TYPE DE MÉDIA</strong>.</td></tr><tr><td>Les touches déclenchent les raccourcis de RetroArch</td><td>Activez <strong>FOCUS CLAVIER</strong>, ou appuyez sur <strong>Arrêt défil</strong>.</td></tr></tbody></table>
