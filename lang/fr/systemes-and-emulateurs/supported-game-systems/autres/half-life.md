# Half Life

<div align="left"><figure><img src="../../../.gitbook/assets/image (815).png" alt="" width="183"><figcaption></figcaption></figure></div>

## Présentation

**Half-Life** (Valve, 1998) est un jeu de tir à la première personne qui a marqué le genre par sa narration sans coupure. Ses extensions **Opposing Force** et **Blue Shift**, et de nombreux mods, utilisent le même moteur.

RetroBat utilise **Xash3D FWGS**, un moteur compatible avec celui d'Half-Life (GoldSrc).

Les fichiers du jeu ne sont pas fournis : utilisez ceux de votre propre exemplaire (Steam).

{% embed url="https://github.com/FWGS/xash3d-fwgs" %}

## En bref

<table><thead><tr><th width="282.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\halflife</code></td></tr><tr><td><strong>Extensions</strong></td><td>.game</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>xash3d</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (fichiers du jeu à fournir)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non : à régler dans le jeu</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non : sauvegardes du jeu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr><tr><td><strong>Pistolets</strong></td><td>—</td></tr><tr><td><strong>Volants</strong></td><td>—</td></tr><tr><td><strong>BIOS optionnels</strong></td><td>—</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire. Copiez le dossier `valve` de votre jeu (et `gearbox`, `bshift` pour les extensions) dans `roms\halflife`.

## Quel format de jeu ?

Un fichier `.game` vide placé dans `roms\halflife` lance un jeu. Son nom doit être celui du dossier du jeu (`gearbox.game` pour le dossier `gearbox`), sauf pour Half-Life : un nom qui contient « half » et « life » (`half-life.game`) lance le jeu du dossier `valve`.

## Contrôles

RetroBat ne configure pas la manette : réglez-la dans les options du jeu. Le jeu se joue aussi au clavier et à la souris.

**CONTRÔLES > INVERSER LA SOURIS**, **AFFICHER CIBLE**, **VISÉE AUTOMATIQUE** et **SENSIBILITÉ DE LA SOURIS** sont réglables dans RetroBat.

### Raccourcis

<table><thead><tr><th width="257.75">Raccourci</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quitter</td></tr></tbody></table>

## Dossiers

<table><thead><tr><th width="290.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Jeux et moteur</td><td><code>roms\halflife</code></td></tr><tr><td>Sauvegardes et configuration</td><td><code>roms\halflife\&#x3C;dossier du jeu></code></td></tr></tbody></table>

## Guides

### Ajouter un jeu

```
roms\halflife\
├── valve\          (fichiers d'Half-Life)
├── gearbox\        (Opposing Force)
├── bshift\         (Blue Shift)
├── cstrike\
├── half-life.game
├── gearbox.game
└── bshift.game
```

{% hint style="info" %}
À chaque lancement, RetroBat copie (ou met à jour) les fichiers du moteur Xash3D dans `roms\halflife` : le moteur doit être dans le dossier des jeux pour fonctionner.
{% endhint %}

### Options

* **FILTRAGE BILINÉAIRE** lisse les textures (activé par défaut), **SYNCHRONISATION VERTICALE**.
* **AUDIO > DÉSACTIVER LE DSP** coupe les effets d'écho et de réverbération.

## Problèmes connus

<table><thead><tr><th width="277.75">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Le jeu lancé n'est pas le bon</td><td>Le nom du fichier <code>.game</code> doit être celui du dossier du jeu.</td></tr></tbody></table>
