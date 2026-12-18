# Future Pinball

<div align="left"><figure><img src="../../../.gitbook/assets/image (942).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Présentation

**Future Pinball** est un programme gratuit pour créer et jouer à des flippers en 3D, sous Windows. Son développement est arrêté, mais la communauté a créé des centaines de tables, recréations de flippers réels ou créations originales.

**BAM** (Better Arcade Mode) est une extension de Future Pinball faite par la communauté : elle améliore l'affichage et le mode borne. Dans RetroBat, les tables se lancent par BAM quand il est présent.

{% embed url="https://en.wikipedia.org/wiki/Future_Pinball" %}

{% embed url="https://futurepinball.com/" %}

## En bref

<table><thead><tr><th width="297.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des tables</strong></td><td><code>roms\fpinball</code></td></tr><tr><td><strong>Extensions</strong></td><td>.fpt .zip .7z .rar</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>fpinball (version bam)</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique, joueur 1</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

L'émulateur `fpinball` a deux versions (core) :

<table><thead><tr><th width="164.5">Version</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>bam</strong> (par défaut)</td><td>Lance la table par BAM : meilleur affichage, captures d'écran dans le dossier <code>screenshots</code> de RetroBat.</td><td>Demande BAM dans <code>emulators\fpinball\BAM</code>. Sans BAM, RetroBat lance Future Pinball directement.</td></tr><tr><td><strong>fpinball</strong></td><td>Lance Future Pinball directement.</td><td>Pas les ajouts de BAM.</td></tr></tbody></table>

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="144">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.fpt</strong></td><td>La table Future Pinball.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong>, <strong>.rar</strong></td><td>La table et ses fichiers dans une archive, décompressée au lancement. RetroBat lance le premier <code>.fpt</code> trouvé.</td></tr></tbody></table>

Certaines tables n'ont besoin que de leur fichier `.fpt` : placez-le directement dans `roms\fpinball`. D'autres demandent des fichiers en plus (polices, musiques, textures en `.fpl`…) : placez la table et ses fichiers dans un sous-dossier.

```
roms\
└─ fpinball\
   └─ 24 (Stern) (2009) (Collectors Edition) (1.01)\
      ├─ 24 (Stern) (2009) (Collectors Edition) (1.01).fpt
      ├─ 24fonts.fpl
      └─ 24textures.fpl
```

## Contrôles

RetroBat configure la manette du joueur 1 dans Future Pinball (pilote DirectInput). Future Pinball ne connaît pas directement les boutons de la manette : RetroBat les retrouve grâce au fichier `system\tools\gamecontrollerdb.txt`. Une manette absente de ce fichier peut être mal configurée.

<table><thead><tr><th width="241.5">Manette RetroBat</th><th>Future Pinball</th></tr></thead><tbody><tr><td>L1</td><td>Flipper gauche</td></tr><tr><td>R1</td><td>Flipper droit</td></tr><tr><td>SUD</td><td>Lancer la bille</td></tr><tr><td>EST</td><td>Changer de caméra</td></tr><tr><td>OUEST</td><td>Pause, tableau des scores</td></tr><tr><td>NORD</td><td>Changer l'affichage (HUD, DMD)</td></tr><tr><td>L3</td><td>Regarder le fronton (backglass)</td></tr><tr><td>R3</td><td>Quitter Future Pinball</td></tr><tr><td>START</td><td>Démarrer une partie</td></tr><tr><td>SELECT</td><td>Insérer une pièce</td></tr></tbody></table>

RetroBat ne règle pas la bousculade (nudge) sur la manette : elle se fait au clavier, avec les touches de Future Pinball.

### Raccourcis

<table><thead><tr><th width="267.75">Action</th><th>Manette</th></tr></thead><tbody><tr><td>Quitter le jeu</td><td>HOTKEY + START</td></tr><tr><td>Capture d'écran</td><td>HOTKEY + R3</td></tr></tbody></table>

## Options utiles

Dans les options avancées du système ou du jeu :

* **RAPPORT D'ASPECT** : 16/9 (par défaut) ou 4/3.
* **SYNCHRONISATION VERTICALE** : activée par défaut.
* **VIDÉO > CAMÉRA** : vue au lancement (TABLE COMPLÈTE, DÉFILEMENT, ANGLE BAS, VUE FIXE).
* **VIDÉO > LA CAMÉRA SUIT LA BILLE**.
* **VIDÉO > MODE TATÉ** : pour un écran vertical (borne de flipper). L'image est tournée si Windows est en paysage ; si Windows est déjà en portrait, elle n'est pas tournée une seconde fois.
* **VIDÉO > RÉSOLUTION DE L'ÉCRAN**, **FORCER PLEIN ÉCRAN**, **INDEX DE L'ÉCRAN** : résolution, plein écran, écran du plateau.
* **RENDU VISUEL > PRÉRÉGLAGE** : qualité graphique MAX (par défaut), MOYEN ou MIN, pour un PC peu puissant.
* **RENDU VISUEL > FILTRAGE DES TEXTURES**, **FILTRAGE ANISOTROPE**, **ANTICRÉNELAGE** : réglages fins de l'image.
* **RENDU VISUEL > MASQUER LA SALLE DE JEU**, **MASQUER LES ORNEMENTS** : retire le décor autour du flipper.
* **AUTOCONFIGURER LES MANETTES** (options générales) : sur NON, RetroBat garde les réglages de manette faits dans Future Pinball.

### DMD

Un DMD est l'afficheur à points des flippers récents. Le sous-menu **DMD** affiche le DMD de la table sur un écran ou un afficheur séparé, avec **dmdext** :

* **DMD EXTERNE** : lance dmdext avec la table. Il faut `dmdext.exe` et `DmdDevice.ini` dans `emulators\fpinball`.
* **ACTIVER DMD VIRTUEL** : DMD dans une fenêtre (activé par défaut avec DMD EXTERNE).
* **ACTIVER ZEDMD**, **ACTIVER PIXELCADE**, **ACTIVER PIN2DMD** : vrais afficheurs DMD de ces marques.

## Dossiers

<table><thead><tr><th width="300.25">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Tables</td><td><code>roms\fpinball</code></td></tr><tr><td>Future Pinball</td><td><code>emulators\fpinball</code></td></tr><tr><td>BAM</td><td><code>emulators\fpinball\BAM</code></td></tr><tr><td>Captures d'écran (version bam)</td><td><code>screenshots</code></td></tr><tr><td>Réglages</td><td>Registre Windows (<code>HKEY_CURRENT_USER\Software\Future Pinball</code>), réécrits par RetroBat à chaque lancement</td></tr></tbody></table>

## Problèmes connus

| Problème                                                                                                                               | Solution                                                                                                                                                                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows demande l'autorisation de lancer Future Pinball en administrateur                                                              | Normal au premier lancement, ou après avoir déplacé RetroBat : Future Pinball doit enregistrer ses composants dans Windows. Acceptez ; la question ne revient plus ensuite.                                                                                             |
| <p>Message d'erreur au lancement d'une table, malgré l'autorisation<br><img src="../../../.gitbook/assets/image (944).png" alt=""></p> | <p>Ouvrez <code>emulators\fpinball</code>, faites un clic droit sur <code>Future Pinball.exe</code> > <strong>Exécuter en tant qu'administrateur</strong>, puis quittez et relancez depuis RetroBat.<br><img src="../../../.gitbook/assets/image (943).png" alt=""></p> |
| Message « Future Pinball requires developper mode enabled in Windows settings »                                                        | Avec une manette branchée, RetroBat le signale si le mode développeur de Windows est désactivé. Activez **Mode développeur** dans **Espace développeurs** (Paramètres de Windows).                                                                                      |
| La table ne démarre pas, ou il manque des textures                                                                                     | La table demande des fichiers en plus : placez-la avec ses fichiers dans un sous-dossier (voir [**Quel format de jeu ?**](future-pinball.md#quel-format-de-jeu)).                                                                                                       |
| La manette ne marche pas, ou mal                                                                                                       | Elle n'est pas dans `gamecontrollerdb.txt`. Réglez-la dans Future Pinball, et mettez **AUTOCONFIGURER LES MANETTES** sur NON.                                                                                                                                           |
| Pause et changement d'affichage inversés (OUEST / NORD)                                                                                | Arrive avec une manette absente de `gamecontrollerdb.txt`.                                                                                                                                                                                                              |
