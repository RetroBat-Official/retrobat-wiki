---
description: Camputers
---

# Camputers Lynx

<div align="left"><figure><img src="../../../.gitbook/assets/image (931).png" alt="" width="361"><figcaption></figcaption></figure></div>

## Présentation

Le **Lynx** (Camputers, 1983) est un micro-ordinateur britannique construit autour d'un processeur Z80 à 4 MHz. Il est sorti en versions 48 Ko, 96 Ko puis 128 Ko, avec un affichage en haute résolution pour l'époque. Environ 30 000 exemplaires ont été vendus avant la faillite de Camputers en 1984. Il ne faut pas le confondre avec la console portable Lynx d'Atari.

{% embed url="https://en.wikipedia.org/wiki/Camputers_Lynx" %}

## En bref

<table><thead><tr><th width="289"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\camplynx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .tap .zip .squashfs</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>jynx</td></tr><tr><td><strong>BIOS</strong></td><td>Jynx : 6 fichiers <code>.rom</code> dans <code>emulators\jynx</code> ; MAME : <code>lynx48k.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (clavier)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>libretro: mame ; MAME par raccourcis ; pas avec Jynx</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>libretro: mame</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur          | Pour qui ?             | Points forts                                                                 | Limites                                                                            |
| ------------------ | ---------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **jynx** (défaut)  | Tout le monde          | Émulateur dédié au Lynx. Charge les cassettes `.tap` et les lance tout seul. | Lynx 48K et 96K seulement. Pas de sauvegarde instantanée.                          |
| **libretro: mame** | Lynx 128K, sauvegardes | Lynx 48K, 96K et 128K, disquettes. Sauvegardes instantanées, jeu en réseau.  | Jeux des listes de MAME (sinon, activer **UTILISER LE CHEMIN COMPLET DE LA ROM**). |
| **mame64** (MAME)  | Utilisateurs de MAME   | Comme libretro: mame, avec MAME autonome.                                    | Sauvegardes instantanées par raccourcis.                                           |

**En cas de doute, gardez Jynx.**

## BIOS

| Fichier                                        | Dossier          | Contenu                                                             | Utilisé par        |
| ---------------------------------------------- | ---------------- | ------------------------------------------------------------------- | ------------------ |
| `lynx48-1.rom`, `lynx48-2.rom`                 | `emulators\jynx` | ROM du Lynx 48K                                                     | Jynx (obligatoire) |
| `lynx96-1.rom`, `lynx96-2.rom`, `lynx96-3.rom` | `emulators\jynx` | ROM du Lynx 96K                                                     | Jynx (obligatoire) |
| `lynx96-3-scorpion.rom`                        | `emulators\jynx` | ROM Scorpion du Lynx 96K                                            | Jynx (obligatoire) |
| `lynx48k.zip`                                  | `bios`           | ROM du Lynx 48K                                                     | MAME               |
| `lynx96k.zip`, `lynx128k.zip`                  | `bios`           | ROM des Lynx 96K et 128K                                            | MAME, ces modèles  |
| `camplynx_cass.xml`, `camplynx_flop.xml`       | `bios\mame\hash` | Listes des cassettes et disquettes de MAME (fournies avec RetroBat) | MAME               |

Jynx lit ses six fichiers `.rom` au démarrage, quel que soit le modèle choisi : s'il en manque un, il ne démarre pas. Si vous n'avez pas `lynx96-3-scorpion.rom`, une copie de `lynx96-3.rom` renommée suffit (seul le modèle Scorpion l'utilise).

## Quel format de jeu ?

<table><thead><tr><th width="163.25">Format</th><th width="124.5">Émulateur</th><th>Description</th></tr></thead><tbody><tr><td><strong>.tap</strong></td><td>Tous</td><td>Cassette.</td></tr><tr><td><strong>.zip</strong>, <strong>.squashfs</strong></td><td>Jynx</td><td>Cassette compressée, décompressée au lancement.</td></tr><tr><td><strong>.zip</strong></td><td>MAME</td><td>Romset d'une liste logicielle de MAME (<code>camplynx_cass</code>, <code>camplynx_flop</code>), au nom exact de la liste.</td></tr></tbody></table>

Avec MAME, RetroBat envoie le **nom** du jeu, sans son chemin : MAME le cherche dans ses listes. Un jeu qui n'est pas dans les listes ne démarre pas, sauf avec **ÉMULATION > UTILISER LE CHEMIN COMPLET DE LA ROM**.

## Contrôles

RetroBat ne configure pas de manette pour le Lynx : il n'a pas de joystick, les jeux se jouent au **clavier** du PC.

* **Jynx** : le clavier du PC sert de clavier du Lynx. **HOTKEY + START** quitte l'émulateur.
* **libretro: mame** : activez **CONTRÔLES > FOCUS CLAVIER** pour que toutes les touches aillent au Lynx, sans déclencher les raccourcis de RetroArch. La touche **Arrêt défil** active ou désactive ce mode en jeu.
* **mame64** : les touches de MAME (TAB, Échap, P…) restent actives par-dessus le clavier émulé. La touche **Arrêt défil** donne tout le clavier au Lynx.

Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../controleurs/pad2key.md).

### Raccourcis

Jynx et MAME utilisent les raccourcis communs de RetroBat. Le core libretro utilise les raccourcis standards de RetroArch. Voir la page [**Raccourcis**](../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                   | Dossier                        |
| ----------------------------------------- | ------------------------------ |
| Jynx : réglages                           | `emulators\jynx\settings.txt`  |
| libretro: mame : sauvegardes instantanées | `saves\camplynx\libretro.mame` |
| MAME : sauvegardes instantanées           | `saves\mame\states`            |
| MAME : configuration des touches          | `saves\mame\cfg`               |

## Guides

### Choisir le modèle

<table><thead><tr><th width="113.25">Émulateur</th><th>Option</th><th>Choix</th></tr></thead><tbody><tr><td>Jynx</td><td><strong>ÉMULATION > MODÈLE DE MACHINE ÉMULÉE</strong></td><td>Lynx 48K (par défaut), Lynx 96K, Lynx 96K avec ROM Scorpion</td></tr><tr><td>MAME</td><td><strong>ÉMULATION > MODÈLE DE MACHINE ÉMULÉE</strong></td><td>Lynx 48K (par défaut), Lynx 128K, Lynx 96K</td></tr></tbody></table>

Un jeu fait pour le 96K ne marche pas toujours sur le 48K : changez de modèle s'il ne démarre pas.

### Démarrage des jeux

* **Jynx** charge la cassette, tape la commande de chargement et lance le jeu.
* **MAME** lance les cassettes des listes de MAME avec un script de démarrage. Si un jeu ne démarre pas, **ÉMULATION > DÉMARRAGE AUTO (TENTATIVE)** propose une autre méthode : **DEPUIS LE FICHIER HASH** (commande lue dans la liste de MAME). Un fichier `.autorun` à côté du jeu, au même nom, peut aussi donner les touches à taper : ligne 1, les touches (`\n` pour Entrée) ; ligne 2 (facultative), le délai en secondes.

### Autres options utiles

<table><thead><tr><th width="114.5">Émulateur</th><th>Option</th><th>Effet</th></tr></thead><tbody><tr><td>Jynx</td><td><strong>RENDU VISUEL > JEU DE COULEURS</strong></td><td>Couleurs de l'écran : normales, écran vert, télévision noir et blanc, couleurs des jeux Level 9, canal vert seul.</td></tr><tr><td>Jynx</td><td><strong>VIDÉO > DÉSACTIVER PLEIN ÉCRAN</strong></td><td>Lance Jynx dans une fenêtre.</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="335.25">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Jynx ne démarre pas (« ROM files are missing or damaged »)</td><td>Un des six fichiers <code>.rom</code> manque dans <code>emulators\jynx</code> (voir <a href="camputers-lynx.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>Le jeu ne démarre pas avec MAME</td><td>Le nom du fichier ne correspond à aucun jeu des listes de MAME : activez <strong>UTILISER LE CHEMIN COMPLET DE LA ROM</strong>, ou prenez Jynx.</td></tr><tr><td>Le jeu plante au chargement</td><td>Il demande un autre modèle : changez <strong>MODÈLE DE MACHINE ÉMULÉE</strong> (96K).</td></tr><tr><td>Les touches déclenchent les raccourcis de RetroArch</td><td>Activez <strong>FOCUS CLAVIER</strong>, ou appuyez sur <strong>Arrêt défil</strong>.</td></tr></tbody></table>
