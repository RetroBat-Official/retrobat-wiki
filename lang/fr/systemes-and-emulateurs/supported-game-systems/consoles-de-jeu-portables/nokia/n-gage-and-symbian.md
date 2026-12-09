---
description: Nokia
---

# N-Gage & Symbian

<div align="left"><figure><img src="../../../../.gitbook/assets/image (914).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

Le **N-Gage** (Nokia, 2003) est à la fois un téléphone mobile et une console portable. Il fonctionne sous Symbian (S60) et lit ses jeux sur des cartes mémoire MMC. Une version revue, le **N-Gage QD**, sort en 2004. Une soixantaine de jeux sont sortis, dont Tony Hawk's Pro Skater, Rayman 3, Splinter Cell ou Pandemonium!.

L'émulateur **EKA2L1** émule les téléphones Symbian : en plus des jeux N-Gage, il lance aussi les jeux et applications d'autres téléphones Nokia (N70, N95, 5230…). D'où le nom du système dans RetroBat : **N-Gage & Symbian**.

{% embed url="https://en.wikipedia.org/wiki/N-Gage_(device)" fullWidth="false" %}

## En bref

<table><thead><tr><th width="264"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\ngage</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ngage .symbian</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>eka2l1</td></tr><tr><td><strong>BIOS</strong></td><td>Firmware du téléphone (<code>SYM.ROM</code> du N-Gage), à installer dans l'émulateur</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Automatique (joueur 1)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

Un seul émulateur : **EKA2L1**, émulateur autonome de téléphones Symbian.

## BIOS

EKA2L1 a besoin du firmware de chaque téléphone émulé. RetroBat ne le fournit pas. Il doit être **installé dans l'émulateur** avant de lancer un jeu (voir [**Guides**](n-gage-and-symbian.md#installer-le-firmware-du-n-gage)). Une fois installé, EKA2L1 le range dans `bios\eka2l1\data\roms`.

<table><thead><tr><th width="126.5">Fichier</th><th>Dossier</th><th>Téléphone</th><th>Utilisé par</th></tr></thead><tbody><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\NEM-4</code></td><td>N-Gage (S60v1) (64a95a4a884cf4cc15a566b856603193)</td><td>Jeux N-Gage (obligatoire)</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RH-29</code></td><td>N-Gage QD (S60v1)</td><td>Facultatif</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-84</code></td><td>N70 (S60v2)</td><td>Facultatif</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-320</code></td><td>N95 (S60v3)</td><td>Facultatif</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-409</code></td><td>XpressMusic 5320d-1 (S60v3)</td><td>Facultatif</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-588</code></td><td>5230 (S60v5)</td><td>Facultatif</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RAE-6</code></td><td>9300 (S80)</td><td>Facultatif</td></tr><tr><td><code>SYM.ROM</code></td><td><code>bios\eka2l1\data\roms\RM-707</code></td><td>X7-00 (Belle)</td><td>Facultatif</td></tr></tbody></table>

RetroBat vérifie la présence du firmware du N-Gage.

## Quel format de jeu ?

<table><thead><tr><th width="131.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.ngage</strong></td><td>Dossier d'un jeu N-Gage (copie de la carte MMC, avec son sous-dossier <code>System\Apps</code>), renommé pour finir par <code>.ngage</code>. RetroBat le monte comme carte mémoire et lance le jeu.</td></tr><tr><td><strong>.symbian</strong></td><td>Fichier texte qui contient le nom d'une application déjà installée dans EKA2L1. Sert pour les autres jeux Symbian.</td></tr></tbody></table>

## Contrôles

RetroBat configure automatiquement la manette du joueur 1.

<table><thead><tr><th width="252.75">Manette RetroBat</th><th>N-Gage</th></tr></thead><tbody><tr><td>Croix directionnelle</td><td>Croix</td></tr><tr><td>SUD</td><td>4</td></tr><tr><td>EST</td><td>5</td></tr><tr><td>OUEST</td><td>1</td></tr><tr><td>NORD</td><td>2</td></tr><tr><td>L1</td><td>3</td></tr><tr><td>R1</td><td>6</td></tr><tr><td>L2</td><td>Étoile (*)</td></tr><tr><td>R2</td><td>Dièse (#)</td></tr><tr><td>Stick droit</td><td>Haut : 0, gauche : 7, bas : 8, droite : 9</td></tr><tr><td>L3</td><td>Touche programmable centrale</td></tr><tr><td>SELECT</td><td>Touche programmable gauche</td></tr><tr><td>START</td><td>Touche programmable droite</td></tr></tbody></table>

La touche verte (appel) est sur la touche **F3** du clavier, la touche rouge (raccrocher) sur **F4**.

### Raccourcis

EKA2L1 utilise les raccourcis communs de RetroBat (**HOTKEY + START** pour quitter). Voir la page [**Raccourcis**](../../../../navigation/hotkeys.md).

## Dossiers

| Contenu                                                                                                  | Dossier                       |
| -------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Jeux                                                                                                     | `roms\ngage`                  |
| Données de l'émulateur (téléphones installés, mémoire du téléphone, carte mémoire, sauvegardes des jeux) | `bios\eka2l1\data`            |
| Applications installées dans l'émulateur                                                                 | `bios\eka2l1\data\drives\e`   |
| Configuration de l'émulateur                                                                             | `emulators\eka2l1\config.yml` |

## Guides

### Installer le firmware du N-Gage

À faire une seule fois, avant le premier jeu. Il faut une copie du firmware du N-Gage (`SYM.ROM`, NEM-4).

1. Copiez `SYM.ROM` dans `bios\eka2l1\data\roms\NEM-4`.
2. Lancez EKA2L1 depuis le menu de RetroBat.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (919).png" alt=""><figcaption></figcaption></figure></div>

3. Choisissez **Fichier > Installer > Appareil**.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (920).png" alt=""><figcaption></figcaption></figure></div>

4. Sélectionnez le fichier `SYM.ROM` du dossier `bios\eka2l1\data\roms\NEM-4`.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (921).png" alt=""><figcaption></figcaption></figure></div>

5. Cliquez sur **Installer**, puis quittez l'émulateur.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (927).png" alt=""><figcaption></figcaption></figure></div>

Le dossier de données de l'émulateur (`bios\eka2l1\data`) est déjà réglé par RetroBat. Les autres téléphones s'installent de la même façon, avec leur propre firmware. Pour les téléphones S60v3 et plus récents, EKA2L1 demande aussi le paquet du firmware (`.rpkg`).

### Ajouter un jeu N-Gage

1. Copiez le dossier du jeu (celui qui contient `System\Apps`) dans `roms\ngage`.
2. Renommez-le pour qu'il finisse par `.ngage`, par exemple `Rayman 3.ngage`. Sans cette extension, RetroBat ne le voit pas.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (922).png" alt=""><figcaption></figcaption></figure></div>

3. Mettez à jour la liste des jeux.

### Ajouter un autre jeu Symbian

Ces jeux s'installent d'abord dans EKA2L1. Un jeu installé n'est visible que sur le téléphone pour lequel il a été installé.

1. Lancez EKA2L1 depuis le menu de RetroBat, choisissez le téléphone, puis installez le jeu (fichier `.sis` ou `.sisx`).

<div align="left"><figure><img src="../../../../.gitbook/assets/image (923).png" alt=""><figcaption></figcaption></figure></div>

2. Notez le nom de l'application (**Application Name**) dans la liste des applications d'EKA2L1.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (924).png" alt=""><figcaption><p>Ici, le nom de l'application est « cakarting ».</p></figcaption></figure></div>

3. Créez un fichier texte dans `roms\ngage`, écrivez-y ce nom exact, puis donnez-lui l'extension `.symbian` (par exemple `Mon jeu.symbian`).

<div align="left"><figure><img src="../../../../.gitbook/assets/image (925).png" alt=""><figcaption></figcaption></figure></div>

4. Dans les options avancées du jeu, réglez **ÉMULATION > APPAREIL SYMBIAN** sur le téléphone où le jeu est installé.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (926).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="warning" %}
Le nom de l'application est parfois différent du titre affiché sous son icône dans l'émulateur. Dans ce cas, cherchez-le dans le dossier `bios\eka2l1\data\drives\e`.
{% endhint %}

### Autres options utiles

<table><thead><tr><th width="306.5">Option</th><th>Effet</th></tr></thead><tbody><tr><td><strong>ÉMULATION > APPAREIL SYMBIAN</strong></td><td>Téléphone émulé. N-Gage (NEM-4) par défaut. Son firmware doit être installé.</td></tr><tr><td><strong>MISE À L'ÉCHELLE DE LA SORTIE</strong></td><td>Agrandissement de l'image (4x par défaut) ou étirement à l'écran. Jeux <code>.ngage</code> seulement.</td></tr><tr><td><strong>VIDÉO > ROTATION DE L'ÉCRAN</strong></td><td>Tourne l'image. Jeux <code>.ngage</code> seulement.</td></tr><tr><td><strong>RENDU VISUEL > FILTRE VIDÉO</strong></td><td>Filtre appliqué à l'image (xBR, CRT, LCD…). Jeux <code>.ngage</code> seulement.</td></tr></tbody></table>

## Problèmes connus

| Problème                                        | Solution                                                                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Le jeu ne démarre pas                           | Le firmware du téléphone choisi dans **APPAREIL SYMBIAN** n'est pas installé dans EKA2L1.                                 |
| Un jeu N-Gage n'apparaît pas                    | Le nom du dossier doit finir par `.ngage`.                                                                                |
| Un jeu `.symbian` ne démarre pas                | Le nom dans le fichier ne correspond pas à l'application, ou le jeu est installé sur un autre téléphone que celui choisi. |
| Mise à l'échelle, rotation ou filtre sans effet | Ces options ne s'appliquent qu'aux jeux `.ngage`.                                                                         |
| Pas de touche verte ou rouge sur la manette     | Elles sont sur les touches **F3** et **F4** du clavier.                                                                   |
