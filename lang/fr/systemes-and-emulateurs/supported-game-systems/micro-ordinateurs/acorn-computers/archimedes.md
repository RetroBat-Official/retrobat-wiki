---
description: Acorn Computers
---

# Archimedes

<div align="left"><figure><img src="../../../../.gitbook/assets/image (928).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

L'**Archimedes** (Acorn Computers, 1987) est le successeur du BBC Micro. C'est le premier ordinateur grand public construit autour d'un processeur **ARM**, conçu par Acorn lui-même : cette famille de processeurs équipe aujourd'hui la plupart des téléphones. Il démarre sur Arthur, puis sur **RISC OS**, un système à fenêtres piloté à la souris. Très rapide pour l'époque, il a été surtout vendu au Royaume-Uni, notamment dans les écoles, et a eu des jeux comme Zarch, Lemmings ou Chocks Away. La gamme a été déclinée jusqu'au milieu des années 1990 (A3000, A5000, A3010, A4000…).

{% embed url="https://fr.wikipedia.org/wiki/Acorn_Archimedes" %}

## En bref

<table><thead><tr><th width="275.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\archimedes</code></td></tr><tr><td><strong>Extensions</strong></td><td>.adf .apd .jfd .ads .adm .adl .ssd .bbc .dsd .st .msa .mfi .dfi .hfe .mfm .td0 .imd .d77 .d88 .1dd .cqm .cqi .dsk .ima .img .ufi .360 .ipf .zip .7z</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>aa310.zip</code>, <code>archimedes_keyboard.zip</code></td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (clavier et souris)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

| Émulateur                   | Pour qui ?           | Points forts                    | Limites                        |
| --------------------------- | -------------------- | ------------------------------- | ------------------------------ |
| **libretro: mame** (défaut) | Tout le monde        | Tous les modèles d'Archimedes.  | Pas de sauvegarde instantanée. |
| **mame64** (MAME)           | Utilisateurs de MAME | MAME autonome, toujours à jour. | Pas de sauvegarde instantanée. |

**En cas de doute, gardez libretro: mame.**

MAME classe encore l'Archimedes comme « ne fonctionnant pas » : son émulation est incomplète, et certains jeux ne marchent pas ou ont des défauts.

## BIOS

| Fichier                   | Dossier          | Contenu                                                                                               | Utilisé par                       |
| ------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------- |
| `aa310.zip`               | `bios`           | ROM d'Arthur et de RISC OS de l'Archimedes 310 et de ses variantes (dont l'A440/1, modèle par défaut) | Tous les émulateurs (obligatoire) |
| `archimedes_keyboard.zip` | `bios`           | Microcontrôleur du clavier                                                                            | Tous les émulateurs (obligatoire) |
| `aa5000.zip`              | `bios`           | ROM de l'A5000                                                                                        | Modèle A5000                      |
| `aa3010.zip`              | `bios`           | ROM des A3010, A3020 et A4000                                                                         | Ces modèles                       |
| `archimedes.xml`          | `bios\mame\hash` | Liste des disquettes de MAME (fournie avec RetroBat)                                                  | Tous les émulateurs               |

## Quel format de jeu ?

Les jeux sont des images de disquettes, surtout en `.adf` (format Acorn). Les autres formats (`.apd`, `.jfd`, `.hfe`…) viennent d'outils de copie. Ils peuvent être compressés en `.zip` ou `.7z`.

## Contrôles

RetroBat ne configure pas de manette pour l'Archimedes : les jeux se jouent au **clavier** et à la **souris** du PC.

* **libretro: mame** : activez **CONTRÔLES > FOCUS CLAVIER** pour que toutes les touches aillent à l'Archimedes, sans déclencher les raccourcis de RetroArch. La touche **Arrêt défil** active ou désactive ce mode en jeu.
* **mame64** : les touches de MAME (TAB, Échap, P…) restent actives par-dessus le clavier émulé. La touche **Arrêt défil** donne tout le clavier à l'Archimedes.

Pour mettre des touches du clavier sur la manette, voir la page [**Clavier / PadToKey**](../../../../controleurs/pad2key.md).

### Raccourcis

Le core libretro utilise les raccourcis standards de RetroArch. MAME utilise les raccourcis communs de RetroBat. Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

<table><thead><tr><th width="326.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>MAME : configuration des touches</td><td><code>saves\mame\cfg</code></td></tr><tr><td>Captures d'écran</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Choisir le modèle

**ÉMULATION > MODÈLE DE MACHINE ÉMULÉE** choisit l'Archimedes émulé. Par défaut : **Archimedes 440/1** (RISC OS 2). Les A5000, A3010, A3020 et A4000 démarrent sur RISC OS 3 et demandent leur propre BIOS (voir [**BIOS**](archimedes.md#bios)).

### Lancer un jeu

La plupart des jeux démarrent tout seuls avec la disquette. Sinon, depuis le bureau de RISC OS, cliquez sur l'icône du lecteur de disquettes (en bas à gauche), puis double-cliquez sur l'application du jeu (son nom commence par « ! »).

## Problèmes connus

<table><thead><tr><th width="294">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu plante ou s'affiche mal</td><td>L'émulation de MAME est incomplète : essayez un autre modèle dans <strong>MODÈLE DE MACHINE ÉMULÉE</strong>, par exemple un modèle RISC OS 3 pour un jeu récent.</td></tr><tr><td>Les touches déclenchent les raccourcis de RetroArch</td><td>Activez <strong>FOCUS CLAVIER</strong>, ou appuyez sur <strong>Arrêt défil</strong>.</td></tr></tbody></table>
