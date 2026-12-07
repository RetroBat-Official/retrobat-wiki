---
description: >-
  Portages PC natifs de jeux console : recompilations, décompilations et autres
  portages communautaires
---

# Recompilations

<div align="left"><figure><img src="../../../.gitbook/assets/image (202).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Présentation

Cette page concerne les portages PC natifs de jeux console, comme les recompilations et les décompilations. Aucun émulateur n'intervient : RetroBat lance directement le portage et attend sa fermeture.

RetroBat ne fournit pas ces portages. Installez-les avec **Quiver Launcher** ou **RecompLauncher**, ou téléchargez-les depuis la page de leur projet, puis fournissez les données du jeu original selon ce que demande chaque portage.

## En bref

<table><thead><tr><th width="287.75"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\recomp</code></td></tr><tr><td><strong>Extensions</strong></td><td>.lnk .game .m3u .bat .decomp</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>quiverlauncher</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun (données du jeu original à fournir selon le portage)</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non, à régler dans chaque portage</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel launcher choisir ?

<table><thead><tr><th width="170.75">Launcher</th><th width="363">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>quiverlauncher</strong> (défaut)</td><td>Grand catalogue de portages de la communauté (recompilations, décompilations), versions 3 et 4 prises en charge, mode TV à la manette, sauvegardes cloud (Quiver 4).</td><td>Windows Defender peut signaler le zip de Quiver (faux positif connu).</td></tr><tr><td><strong>recomplauncher</strong></td><td>Installe et met à jour les recompilations de son catalogue à partir de vos jeux, mode Big Picture à la manette, copies de sauvegarde automatiques.</td><td>Catalogue plus petit.</td></tr></tbody></table>

Le choix de l'émulateur ne bloque rien : quel que soit le launcher choisi, RetroBat lance chaque jeu avec le bon launcher (un jeu RecompLauncher par RecompLauncher, un jeu Quiver par Quiver, un autre portage tel quel).

## Quel format de jeu ?

<table><thead><tr><th width="134">Format</th><th>Contenu</th></tr></thead><tbody><tr><td><strong>.lnk</strong></td><td>Raccourci Windows : créé par le scan de Quiver Launcher, ou raccourci du bureau d'un portage installé ailleurs (lancé tel quel, avec sa cible, ses arguments et son dossier de travail).</td></tr><tr><td><strong>.m3u</strong></td><td>Fichier texte avec le chemin de l'exécutable sur la première ligne : chemin complet, ou relatif au dossier du <code>.m3u</code> (par exemple <code>..\..\emulators\recomplauncher\data\games\&#x3C;jeu>\&#x3C;jeu>.exe</code>). Créé par le scan pour les jeux RecompLauncher et les nouveaux jeux Quiver 3.</td></tr><tr><td><strong>.game</strong></td><td>Fichier texte avec le chemin de l'exécutable sur la première ligne. Les lignes suivantes sont passées en arguments. Un chemin commençant par <code>.\</code> est relatif au dossier du fichier.</td></tr><tr><td><strong>.bat</strong></td><td>Fichier batch, exécuté directement.</td></tr><tr><td><strong>.decomp</strong></td><td>Portage decomp, voir la section <a href="recomp.md#portages-decomp-.decomp"><strong>Portages decomp (.decomp)</strong></a>.</td></tr></tbody></table>

Un `.m3u` que vous avez modifié à la main n'est pas réécrit par le scan.

Si le processus du jeu ne porte pas le même nom que l'exécutable, créez un fichier `.gameexe` portant le même nom que le jeu, qui contient le nom du processus.

## Contrôles

* RetroBat ne configure pas automatiquement les manettes pour ces portages. Réglez les contrôles dans chaque portage.
* **HOTKEY + START** ferme le jeu et revient à RetroBat. Dans Quiver Launcher ou RecompLauncher, il ferme le launcher.

## Quiver Launcher

{% embed url="https://github.com/tgeorgiadis/quiver-launcher" %}

Quiver Launcher télécharge, installe et met à jour les portages de la communauté depuis les releases GitHub et GitLab. RetroBat gère **Quiver 4** et l'ancienne version **3.x** (la version est reconnue automatiquement).

* **Ouverture :** sélectionnez Quiver Launcher dans le menu de RetroBat (téléchargé à la première utilisation), ou activez **INTERFACE UTILISATEUR > DÉMARRER LE LAUNCHER** dans les options avancées du système ou d'un jeu. En plein écran, Quiver 4 s'ouvre en **mode TV** (interface à la manette), sauf si vous avez réglé ce mode vous-même dans Quiver.

<div align="left"><figure><img src="../../../.gitbook/assets/image (203).png" alt=""><figcaption><p>Démarrer QuiverLauncher depuis le menu RetroBat...</p></figcaption></figure></div>

<div align="left"><figure><img src="../../../.gitbook/assets/image (204).png" alt=""><figcaption><p>... ou activer DEMARRER LE LAUNCHER depuis les options avancées du système ou du jeu.</p></figcaption></figure></div>

* **Ajout des jeux :**
  1. Installez les jeux dans Quiver Launcher et fournissez leurs données.
  2. Ajoutez-les à RetroBat en activant **MENU PRINCIPAL > PARAMÈTRES DES JEUX > ANALYSE DES RECOMPILATIONS (QUIVER / RECOMPLAUNCHER)**, ou manuellement en déplaçant un raccourci du bureau dans `roms\recomp`.
  3. Mettez à jour la liste des jeux ou redémarrez RetroBat.
* **Données des jeux originaux :** RetroBat ajoute aux dossiers « Game copies » de Quiver 4 les dossiers de `roms` qui contiennent des jeux (par exemple `roms\n64` pour un portage N64). Quiver y cherche d'abord le jeu original demandé par un portage. Les dossiers que vous avez ajoutés vous-même sont gardés.
* **Au lancement d'un jeu :**
  * **Quiver 4** : RetroBat passe par Quiver (`QuiverLauncher.exe --launch`), qui prépare et lance le jeu, sauvegardes cloud comprises. Si Quiver refuse de lancer le jeu, RetroBat affiche la raison donnée par Quiver.
  * **Quiver 3.x** : le jeu démarre directement, suit le réglage plein écran / fenêtré de RetroBat, et range sa configuration et ses sauvegardes dans `emulators\quiverlauncher\Apps\<jeu>`. Si le dossier d'un jeu contient plusieurs exécutables, choisissez-en un d'abord dans Quiver Launcher, sinon le scan l'ignore.
* Pour Perfect Dark, l'option **PERFECT DARK > RÉGION** choisit l'exécutable Europe, USA ou Japon.

{% hint style="warning" %}
Windows Defender peut signaler le zip de Quiver Launcher comme dangereux : c'est un faux positif connu du projet.
{% endhint %}

## RecompLauncher

{% embed url="https://github.com/elripalda/RecompLauncher" %}

RecompLauncher installe et met à jour les recompilations de son catalogue, à partir de vos propres jeux.

* **Ouverture :** sélectionnez RecompLauncher dans le menu de RetroBat, ou choisissez l'émulateur **RECOMPLAUNCHER** et activez **INTERFACE UTILISATEUR > DÉMARRER LE LAUNCHER**. En plein écran, il s'ouvre en mode **Big Picture** (interface à la manette).
* **Premier lancement :** pas d'assistant de configuration. RetroBat crée la bibliothèque et y ajoute le dossier `roms`, où RecompLauncher cherche les jeux que vous possédez.
* **Ajout des jeux :** installez les jeux dans RecompLauncher, puis activez **ANALYSE DES RECOMPILATIONS (QUIVER / RECOMPLAUNCHER)** : RetroBat crée un fichier `<jeu> (RecompLauncher).m3u` dans `roms\recomp` pour chaque jeu installé.
* **Au lancement d'un jeu :** RetroBat le lance par RecompLauncher, sans afficher la bibliothèque. Si « Big Picture au démarrage » est activé dans RecompLauncher, le jeu démarre aussi en mode Big Picture. Certains jeux affichent d'abord leur propre menu (les recompilations N64 n'ont pas de démarrage direct ; pour Dusklight, voir le réglage « Skip Dusklight Main Menu »).
* **Sauvegardes :** les jeux gardent leurs sauvegardes là où ils les mettent (souvent dans `%APPDATA%`). Après chaque partie, RecompLauncher en garde une copie zip dans `emulators\recomplauncher\data\saves` (les 10 dernières).
* Les statistiques d'utilisation de RecompLauncher sont désactivées.
* Si vous déplacez le dossier RetroBat, les chemins de la bibliothèque sont mis à jour au lancement suivant.

## Portages installés ailleurs

Un portage installé ailleurs sur votre ordinateur peut aussi être ajouté dans `roms\recomp`, avec un raccourci `.lnk`, un fichier `.game`, `.m3u` ou `.bat` (voir [**Quel format de jeu ?**](recomp.md#quel-format-de-jeu)). Il est lancé tel quel.

## Portages decomp (.decomp)

Un fichier `.decomp` placé dans le dossier d'une console fait apparaître le portage dans la liste des jeux de cette console. Il est toujours lancé comme un portage decomp, quel que soit l'émulateur choisi. Par exemple, un portage de Star Fox 64 peut se trouver dans `roms\n64`.

Systèmes qui acceptent les fichiers `.decomp` : MAME, CPS-III, Model 1, Model 2, Model 3, Naomi, Naomi 2, Saturn, Super Nintendo, Nintendo 64, GameCube, Wii, Wii U, Switch, Game Boy Advance, Nintendo DS, Nintendo 3DS, PlayStation, PlayStation 2, PlayStation 3, PlayStation 4, PSP, PS Vita, Xbox et Xbox 360, ainsi que `roms\recomp`.

{% hint style="warning" %}
RetroBat parcourt les sous-dossiers : les fichiers au format de la console (par exemple `.zip` ou `.wad`) présents dans le dossier d'un portage apparaissent aussi dans la liste des jeux.
{% endhint %}

* **Contenu du fichier :** il peut être vide ; RetroBat lance alors le premier `.exe` situé à côté. Pour choisir un exécutable, écrivez sur la première ligne :
  * son nom, avec ou sans `.exe` (seul le dossier du `.decomp` est parcouru) ;
  * ou son chemin, complet ou relatif au dossier du `.decomp` (par exemple `D:\Ports\Starship\Starship.exe`, `.\bin\Starship.exe` ou `..\Ports\Starship\Starship`), avec ou sans guillemets et sans `.exe` obligatoire. Le portage est alors lancé depuis le dossier de l'exécutable, et le dossier du `.decomp` peut ne contenir aucun exécutable.
* Un nom ou un chemin introuvable revient au premier exécutable du dossier du `.decomp`.
* **Nom de processus différent :** créez un fichier `.gameexe` portant le même nom, à côté du `.decomp`, qui contient le nom du processus. RetroBat l'attend environ 6 secondes, puis attend sa fermeture.

## Dossiers

| Contenu                                         | Dossier                                                                 |
| ----------------------------------------------- | ----------------------------------------------------------------------- |
| Jeux (raccourcis, `.m3u`…)                      | `roms\recomp`                                                           |
| Quiver 4 : réglages et bibliothèque             | `emulators\quiverlauncher\data`                                         |
| Quiver 4 : jeux installés                       | `emulators\quiverlauncher\data\apps` (ou le dossier choisi dans Quiver) |
| Quiver 4 : journal (erreurs de lancement)       | `emulators\quiverlauncher\data\quiver.log`                              |
| Quiver 3.x : jeux, configuration et sauvegardes | `emulators\quiverlauncher\Apps\<jeu>`                                   |
| RecompLauncher : jeux installés                 | `emulators\recomplauncher\data\games`                                   |
| RecompLauncher : réglages                       | `emulators\recomplauncher\data`                                         |
| RecompLauncher : copies de sauvegarde (zip)     | `emulators\recomplauncher\data\saves`                                   |

## Guides

### Passer de Quiver 3 à Quiver 4

Au premier lancement, Quiver 4 propose d'importer la bibliothèque de la version 3 : rien n'est déplacé sans votre accord. L'ancien dossier `current` de Quiver 3 reste sur le disque. Lancez ensuite **ANALYSE DES RECOMPILATIONS** : les raccourcis et `.m3u` existants qui fonctionnent encore sont gardés, les autres sont remplacés par des raccourcis Quiver 4.

### Mise à jour depuis N64RecompLauncher

Quiver Launcher remplace N64RecompLauncher. Copiez `roms\n64recomp` vers `roms\recomp`, puis réinstallez vos jeux dans Quiver Launcher : ils ne sont pas transférés.

Pour garder vos sauvegardes, copiez-les de `emulators\n64recomplauncher\RecompiledGames\<jeu>` vers `emulators\quiverlauncher\Apps\<jeu>`.

## Problèmes connus

<table><thead><tr><th width="319">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Un jeu Quiver 4 ne se lance pas</td><td>RetroBat affiche la raison donnée par Quiver (jeu original manquant, installation incomplète…). Le détail est dans <code>emulators\quiverlauncher\data\quiver.log</code>. Ouvrez Quiver Launcher pour corriger l'installation du jeu.</td></tr><tr><td>Un jeu installé n'apparaît pas après le scan</td><td>Quiver 3.x : choisissez l'exécutable du jeu dans Quiver Launcher s'il en a plusieurs. Puis relancez <strong>ANALYSE DES RECOMPILATIONS</strong> et mettez à jour la liste des jeux.</td></tr><tr><td>Windows Defender bloque Quiver Launcher</td><td>Faux positif connu : autorisez le fichier dans Windows Defender.</td></tr><tr><td>Le jeu démarre sur son propre menu</td><td>C'est le menu du jeu (recompilations N64, Dusklight…), pas celui du launcher.</td></tr></tbody></table>
