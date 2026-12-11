---
description: Acorn Computers
---

# BBC Micro

<div align="left"><figure><img src="../../../../.gitbook/assets/image (930).png" alt="" width="464"><figcaption></figcaption></figure></div>

## Présentation

Le **BBC Micro** (Acorn Computers, 1981) a été conçu pour le programme d'initiation à l'informatique de la BBC, la télévision publique britannique. Il repose sur un processeur 6502 à 2 MHz, avec 16 Ko (Model A) ou 32 Ko (Model B) de mémoire. Il a équipé la plupart des écoles du Royaume-Uni. Ses jeux sont nombreux, dont Elite, Repton, Chuckie Egg ou Exile. Acorn l'a décliné en **Master 128** (1986) et **Master Compact**.

{% embed url="https://fr.wikipedia.org/wiki/BBC_Micro" %}

## En bref

<table><thead><tr><th width="285.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\bbcmicro</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ssd .dsd .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td>MAME : <code>bbcb.zip</code>, <code>bbc_acorn8271.zip</code>, <code>saa5050.zip</code> ; libretro: b2 : aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>libretro: b2 : automatique (joystick) ; MAME : non (clavier, joystick en option)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="145.25">Émulateur</th><th>Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (défaut)</td><td>Romsets MAME</td><td>Cassettes et disquettes des listes de MAME, démarrage automatique. Model B, Master 128, Master 512, Master Compact.</td><td>Pour un fichier hors des listes de MAME, il faut activer <strong>UTILISER LE CHEMIN COMPLET DE LA ROM</strong>. Pas de sauvegarde instantanée.</td></tr><tr><td><strong>libretro: b2</strong></td><td>Disquettes <code>.ssd</code> / <code>.dsd</code></td><td>Émulateur dédié au BBC Micro, très précis. Démarre toutes les disquettes, sans BIOS. Joystick sur la manette.</td><td>Disquettes seulement (pas de cassettes). Pas de sauvegarde instantanée.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>Utilisateurs de MAME</td><td>Comme libretro: mame, avec MAME autonome.</td><td>Pas de sauvegarde instantanée.</td></tr></tbody></table>

**En cas de doute, gardez libretro: mame pour les romsets MAME, et prenez libretro: b2 pour les disquettes `.ssd` / `.dsd` d'autres sources.**

## BIOS

libretro: b2 n'a besoin d'aucun BIOS. Pour MAME :

| Fichier                                | Dossier             | Contenu                                                                  | Utilisé par                            |
| -------------------------------------- | ------------------- | ------------------------------------------------------------------------ | -------------------------------------- |
| `bbcb.zip`                             | `bios`              | ROM du Model B (système et BASIC)                                        | MAME (obligatoire)                     |
| `bbc_acorn8271.zip`                    | `bios`              | ROM du contrôleur de disquettes                                          | MAME (obligatoire)                     |
| `saa5050.zip`                          | `bios`              | Générateur de caractères du mode Teletext                                | MAME (obligatoire)                     |
| `bbcm.zip`                             | `bios`              | ROM du Master 128                                                        | MAME, modèles Master 128 et Master 512 |
| `bbc_tube_80186.zip`                   | `bios`              | ROM du second processeur 80186                                           | MAME, modèle Master 512                |
| `bbcmc.zip`                            | `bios`              | ROM du Master Compact                                                    | MAME, modèle Master Compact            |
| `bbc_bitstik1.zip`, `bbc_bitstik2.zip` | `bios`              | ROM des joysticks Bitstik                                                | MAME, avec ces joysticks               |
| `bbc.zip`                              | `bios\mame\samples` | Bruits du moteur du lecteur de cassettes                                 | MAME (facultatif)                      |
| `bbc_cass.xml`, `bbcb_flop.xml`…       | `bios\mame\hash`    | Listes des cassettes, disquettes et ROM de MAME (fournies avec RetroBat) | MAME                                   |

## Quel format de jeu ?

<table><thead><tr><th width="149.5">Format</th><th width="155.25">Émulateur</th><th>Description</th></tr></thead><tbody><tr><td><strong>.ssd</strong>, <strong>.dsd</strong></td><td>Tous</td><td>Disquette simple face (<code>.ssd</code>) ou double face (<code>.dsd</code>).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>MAME</td><td>Romset d'une liste logicielle de MAME (cassette, disquette ou ROM), au nom exact de la liste.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>libretro: b2</td><td>Disquette compressée.</td></tr></tbody></table>

Avec MAME, RetroBat envoie le **nom** du jeu, sans son chemin : MAME le cherche dans ses listes. Un jeu qui n'est pas dans les listes (nom différent) ne démarre pas, sauf avec **ÉMULATION > UTILISER LE CHEMIN COMPLET DE LA ROM**.

## Contrôles

### libretro: b2

RetroBat configure automatiquement la manette : elle sert de joystick analogique BBC.

<table><thead><tr><th width="246.5">Manette RetroBat</th><th>BBC Micro</th></tr></thead><tbody><tr><td>Stick gauche</td><td>Joystick (joueurs 1 et 2)</td></tr><tr><td>EST</td><td>Bouton de tir</td></tr></tbody></table>

Les jeux qui se jouent au clavier se jouent au **clavier** du PC. Activez **CONTRÔLES > FOCUS CLAVIER** pour que toutes les touches aillent au BBC, sans déclencher les raccourcis de RetroArch (touche **Arrêt défil** en jeu).

### MAME (libretro: mame et mame64)

Par défaut, aucun joystick n'est branché : les jeux se jouent au **clavier** du PC. **CONTRÔLES > TYPE DE JOYSTICK** branche un joystick, piloté par la manette :

<table><thead><tr><th width="319">Choix</th><th>Effet</th></tr></thead><tbody><tr><td><strong>Joysticks analogiques Acorn</strong></td><td>Deux joysticks analogiques : stick gauche, bouton de tir sur SUD.</td></tr><tr><td><strong>Acorn Bitstik</strong>, <strong>Robo Bitstik 2</strong></td><td>Joysticks de dessin (demandent leur BIOS).</td></tr><tr><td><strong>Voltmace Delta 3b Twin Joysticks</strong></td><td>Deux joysticks Voltmace.</td></tr></tbody></table>

* **libretro: mame** : activez **CONTRÔLES > FOCUS CLAVIER** pour donner tout le clavier au BBC (touche **Arrêt défil** en jeu).
* **mame64** : les touches de MAME (TAB, Échap, P…) restent actives par-dessus le clavier émulé. La touche **Arrêt défil** donne tout le clavier au BBC.

Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

### Raccourcis

Les cores libretro utilisent les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="339">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>MAME : configuration des touches</td><td><code>saves\mame\cfg</code></td></tr><tr><td>MAME : bruits du lecteur de cassettes</td><td><code>bios\mame\samples</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Démarrage des jeux

* **libretro: b2** démarre toutes les disquettes tout seul.
* **MAME** démarre tout seul les cassettes et les disquettes (un script tape la commande de chargement, par exemple `*EXEC !BOOT` pour une disquette). Si un jeu ne démarre pas, **ÉMULATION > DÉMARRAGE AUTO (TENTATIVE)** propose deux autres méthodes : **DEPUIS LE FICHIER HASH** (commande lue dans la liste de MAME) ou **DEPUIS LES CROCHETS DU NOM DE LA ROM** (le nom du programme à lancer est écrit entre crochets dans le nom du fichier, par exemple `Mon jeu [ELITE].ssd`, avec **UTILISER LE CHEMIN COMPLET DE LA ROM**).

Pour un jeu particulier, un fichier `.autorun` à côté du jeu, au même nom, donne les touches à taper : ligne 1, les touches (`\n` pour Entrée) ; ligne 2 (facultative), le délai en secondes.

### Choisir le modèle

* **MAME** : **ÉMULATION > MODÈLE DE MACHINE ÉMULÉE** : Model B (par défaut), Master 128, Master 512, Master Compact.
* **libretro: b2** : **ÉMULATION > MODÈLE DE MACHINE ÉMULÉE** : Model B avec différents contrôleurs de disquettes (Acorn 1770 par défaut, Watford, Opus), B+, B+128, Master 128.

## Problèmes connus

<table><thead><tr><th width="335.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu ne démarre pas avec MAME</td><td>Le nom du fichier ne correspond à aucun jeu des listes de MAME : activez <strong>UTILISER LE CHEMIN COMPLET DE LA ROM</strong>, ou prenez <strong>libretro: b2</strong> pour une disquette.</td></tr><tr><td>Une cassette ne se charge pas avec libretro: b2</td><td>b2 ne lit que les disquettes : prenez MAME.</td></tr><tr><td>Le joystick ne répond pas avec MAME</td><td>Branchez-en un avec <strong>TYPE DE JOYSTICK</strong>.</td></tr><tr><td>Les touches déclenchent les raccourcis de RetroArch</td><td>Activez <strong>FOCUS CLAVIER</strong>, ou appuyez sur <strong>Arrêt défil</strong>.</td></tr></tbody></table>
