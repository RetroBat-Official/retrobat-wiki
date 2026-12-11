---
description: Acorn Computers
---

# ATOM

<div align="left"><figure><img src="../../../../.gitbook/assets/image (929).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

L'**Atom** (Acorn Computers, 1980) est le premier ordinateur grand public d'Acorn, vendu en kit ou monté. Il repose sur un processeur 6502 à 1 MHz, avec 2 Ko de mémoire de base (jusqu'à 12 Ko), un BASIC intégré et un affichage monochrome. Il se programme au clavier et charge ses programmes depuis des cassettes. Son successeur, le BBC Micro, reprendra beaucoup de ses idées.

{% embed url="https://fr.wikipedia.org/wiki/Acorn_Computers" %}

## En bref

<table><thead><tr><th width="279"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\atom</code></td></tr><tr><td><strong>Extensions</strong></td><td>.wav .tap .csw .uef .mfi .dfi .hfe .mfm .td0 .imd .d77 .d88 .1dd .cqm .cqi .dsk .40t .atm .bin .rom .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>atom.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (clavier)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="156.5">Émulateur</th><th width="148.75">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Tout le monde</td><td>Sauvegardes instantanées, jeu en réseau.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>MAME autonome, toujours à jour.</td><td>Sauvegardes instantanées par raccourcis.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame.**

## BIOS

<table><thead><tr><th width="156.5">Fichier</th><th width="161.25">Dossier</th><th>Contenu</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>atom.zip</code></td><td><code>bios</code></td><td>ROM du BASIC et du calcul en virgule flottante</td><td>Tous les émulateurs (obligatoire)</td></tr><tr><td><code>atom_cass.xml</code>, <code>atom_flop.xml</code>, <code>atom_rom.xml</code></td><td><code>bios\mame\hash</code></td><td>Listes des cassettes, disquettes et ROM de MAME (fournies avec RetroBat)</td><td>Tous les émulateurs</td></tr></tbody></table>

## Quel format de jeu ?

<table><thead><tr><th width="354">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.uef</strong>, <strong>.csw</strong>, <strong>.tap</strong>, <strong>.wav</strong></td><td>Cassette.</td></tr><tr><td><strong>.40t</strong>, <strong>.dsk</strong> et autres images de disquettes</td><td>Disquette (lecteur 1).</td></tr><tr><td><strong>.atm</strong></td><td>Programme chargé directement en mémoire (chargement rapide).</td></tr><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>ROM d'extension.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Un de ces fichiers compressé, ou romset d'une liste logicielle de MAME (<code>atom_cass</code>, <code>atom_flop</code>, <code>atom_rom</code>).</td></tr></tbody></table>

RetroBat choisit le lecteur d'après l'extension. Pour un fichier mal reconnu, **ÉMULATION > FORCER LE TYPE DE MÉDIA** impose cassette, disquette, cartouche ou chargement rapide.

## Contrôles

RetroBat ne configure pas de manette pour l'Atom : il n'a pas de joystick, les jeux se jouent au **clavier** du PC.

* **libretro: mame** : activez **CONTRÔLES > FOCUS CLAVIER** pour que toutes les touches aillent à l'Atom, sans déclencher les raccourcis de RetroArch. La touche **Arrêt défil** active ou désactive ce mode en jeu.
* **mame64** : les touches de MAME (TAB, Échap, P…) restent actives par-dessus le clavier émulé. La touche **Arrêt défil** donne tout le clavier à l'Atom.

Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                   | Dossier                    |
| ----------------------------------------- | -------------------------- |
| libretro: mame : sauvegardes instantanées | `saves\atom\libretro.mame` |
| MAME : sauvegardes instantanées           | `saves\mame\states`        |
| MAME : configuration des touches          | `saves\mame\cfg`           |

## Guides

### Lancer un jeu

Par défaut, l'Atom démarre sur son BASIC. Avec une disquette, RetroBat affiche son contenu (`*DOS`, `*DIR`, `*CAT`) : tapez ensuite la commande de lancement, par exemple `*RUN"NOM"`. Avec une cassette, tapez `*RUN"NOM"` (ou `*RUN""` pour le premier programme).

Pour les jeux des listes de MAME (romsets au nom exact de la liste), activez **ÉMULATION > DÉMARRAGE AUTO (TENTATIVE)** : RetroBat lit la commande de lancement dans la liste et la tape pour vous.

### Fichier .autorun

Pour démarrer un jeu tout seul, créez à côté de lui un fichier texte au même nom, avec l'extension `.autorun` (par exemple `Mon jeu.autorun` pour `Mon jeu.uef`) :

* ligne 1 : les touches à taper, avec `\n` pour la touche Entrée ;
* ligne 2 (facultative) : le délai avant de taper, en secondes (3 par défaut).

## Problèmes connus

<table><thead><tr><th width="369">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu reste sur l'écran du BASIC</td><td>C'est normal : tapez la commande de lancement, ou utilisez <strong>DÉMARRAGE AUTO (TENTATIVE)</strong> ou un fichier <code>.autorun</code>.</td></tr><tr><td>Le fichier est chargé dans le mauvais lecteur</td><td>Réglez <strong>FORCER LE TYPE DE MÉDIA</strong>.</td></tr><tr><td>Les touches déclenchent les raccourcis de RetroArch</td><td>Activez <strong>FOCUS CLAVIER</strong>, ou appuyez sur <strong>Arrêt défil</strong>.</td></tr></tbody></table>
