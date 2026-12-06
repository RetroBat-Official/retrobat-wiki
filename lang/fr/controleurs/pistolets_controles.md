---
description: Bang Bang !
---

# Contrôle des pistolets

Cette page liste les systèmes et émulateurs dans lesquels RetroBat configure les pistolets, et le mappage des boutons. Pour brancher un pistolet, l'activer et régler les options communes, voir [Pistolets](supported-controllers/lightguns/).

## Comment RetroBat configure un pistolet

Un pistolet fonctionne comme une souris (visée et boutons), souvent avec un clavier pour ses boutons supplémentaires. Dans chaque émulateur, RetroBat les affecte au pistolet émulé selon la même logique :

<table><thead><tr><th width="386.5">Bouton du pistolet</th><th>Mappage par défaut</th></tr></thead><tbody><tr><td>Gâchette</td><td>Clic gauche</td></tr><tr><td>Deuxième bouton (recharge, A, curseur…, selon le pistolet)</td><td>Clic droit</td></tr><tr><td>Troisième bouton</td><td>Clic milieu</td></tr><tr><td>Start</td><td>Touche 1 (J1), 2 (J2), 3 (J3), 4 (J4)</td></tr><tr><td>Crédit / Select</td><td>Touche 5 (J1), 6 (J2), 7 (J3), 8 (J4)</td></tr></tbody></table>

* **Recharge** : dans la plupart des jeux, on recharge en tirant hors de l'écran. Si votre pistolet ne peut pas tirer hors de l'écran, activez **BOUTON POUR RECHARGER**.
* **INVERSER GÂCHETTE ET RECHARGE** inverse les clics gauche et droit (ex. Wii Zapper).
* **Wiimote avec DolphinBar** : les boutons envoient d'autres touches, RetroBat adapte le mappage (croix droite = Start, croix gauche = Crédit). Voir [Wiimote & DolphinBar](supported-controllers/lightguns/wiimotedolphinbar.md).
* **RetroArch** : les boutons de votre manette restent aussi affectés aux boutons du pistolet (Start, Select, boutons auxiliaires, croix), vous pouvez donc utiliser une manette en plus du pistolet.

## Activer les pistolets

Pour les jeux de tir, les pistolets sont activés automatiquement (voir [Pistolets](supported-controllers/lightguns/)). Exceptions :

* **RPCS3** : choisissez le type de pistolet avec **ACTIVER LES PISTOLETS** (**SOURIS BRUTE** pour le GunCon 3, **PS EYE** pour les jeux PlayStation Move). Il n'est jamais activé automatiquement.
* **Hypseus** et **Singe 2** : le pistolet fonctionne toujours comme une souris, il n'y a pas d'option à activer.
* **Wii** : les Wiimotes sont utilisées comme de vraies Wiimotes, voir la page [Wii](../systemes-and-emulateurs/supported-game-systems/consoles-de-jeu/nintendo-consoles-de-jeu/wii.md).
* **Keisho**, **lr-sm2** et **Odin** : sans pistolet, les jeux de tir restent jouables, on vise à la souris (et au stick d'une manette pour Keisho et lr-sm2).
* **Mednafen** : l'option **ACTIVER LES PISTOLETS** propre à Mednafen force le pistolet ou le désactive.
* **Mesen** : **PORT DU PISTOLET** choisit le port (Zapper et Super Scope sur le port 2, Light Phaser sur le port 1 par défaut).

## Systèmes et émulateurs compatibles

La colonne **Pistolets** donne le nombre de pistolets que RetroBat peut configurer en même temps. Le jeu doit aussi gérer plusieurs joueurs.

<table><thead><tr><th width="182.25">Système</th><th width="161.75">Émulateur</th><th width="139">Pistolets</th><th>Remarques</th></tr></thead><tbody><tr><td>Arcade</td><td>lr-fbneo</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>lr-mame, lr-mame2003_plus, lr-mame2016</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>MAME (mame64, groovymame)</td><td>Jusqu'à 4</td><td></td></tr><tr><td>3DO</td><td>lr-opera</td><td>Jusqu'à 4</td><td>Pistolet 3DO ; pistolet de borne avec le BIOS <code>3do_arcade_saot.bin</code></td></tr><tr><td>ActionMax, Daphne, Singe</td><td>hypseus</td><td>Plusieurs</td><td>Une souris par pistolet (sauf avec <strong>UN SEUL PISTOLET</strong>)</td></tr><tr><td></td><td>singe2</td><td>1</td><td></td></tr><tr><td>Amiga</td><td>amiberry</td><td>2</td><td>Crayon optique ou Trojan Phazer (<strong>TYPE DE PISTOLET</strong>)</td></tr><tr><td>Amstrad CPC, GX4000</td><td>lr-cap32</td><td>Jusqu'à 4</td><td>Phaser ou Gunstick (<strong>LIGHTGUN MODE</strong>)</td></tr><tr><td>Atari 2600</td><td>lr-stella</td><td>Jusqu'à 4</td><td></td></tr><tr><td>Atomiswave, Naomi, Naomi 2</td><td>lr-flycast</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>flycast</td><td>2 (4 avec DemulShooter)</td><td>DemulShooter pour Naomi et Atomiswave seulement</td></tr><tr><td></td><td>demul</td><td>1 (2 avec DemulShooter)</td><td></td></tr><tr><td>Commodore 64, 128, VIC-20</td><td>lr-vice (x64, x64sc, x128, xvic)</td><td>1</td><td>Port 1 uniquement. Pas de pistolet sur Plus/4 ni PET</td></tr><tr><td>Dreamcast</td><td>lr-flycast</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>flycast</td><td>2</td><td></td></tr><tr><td></td><td>demul</td><td>1</td><td></td></tr><tr><td>Hikaru</td><td>odin</td><td>2</td><td>Brave Firefighters. Sans pistolet, la souris vise pour le joueur 1</td></tr><tr><td>Lindbergh</td><td>linuxloader</td><td>1 (4 avec DemulShooter ou U-Shoot)</td><td>Outil choisi avec <strong>OUTIL POUR GUNS</strong></td></tr><tr><td></td><td>teknoparrot</td><td>Jusqu'à 4</td><td></td></tr><tr><td>Master System</td><td>lr-genesis_plus_gx, lr-genesis_plus_gx_wide</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>lr-gearsystem</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>mesen</td><td>1</td><td></td></tr><tr><td></td><td>bizhawk (SMSHawk)</td><td>1</td><td></td></tr><tr><td>Mega Drive / Genesis, Mega-CD</td><td>lr-genesis_plus_gx, lr-genesis_plus_gx_wide</td><td>1</td><td>Menacer ou Justifier (<strong>TYPE DE PISTOLET</strong>)</td></tr><tr><td>Model 2</td><td>m2emulator</td><td>2</td><td>DemulShooter démarre automatiquement avec 2 pistolets</td></tr><tr><td></td><td>keisho</td><td>2</td><td>Sans pistolet : viseur et visée à la souris ou au stick</td></tr><tr><td></td><td>lr-sm2</td><td>2</td><td>Sans pistolet : visée à la souris ou au stick</td></tr><tr><td>Model 3</td><td>supermodel</td><td>2</td><td>2 pistolets nécessitent <strong>MULTI-PISTOLETS (RAW INPUT)</strong> (activé par défaut)</td></tr><tr><td></td><td>keisho</td><td>2</td><td>Sans pistolet : viseur et visée à la souris ou au stick</td></tr><tr><td></td><td>model3-vulkan</td><td>2</td><td>Viseur affiché seulement sans vrai pistolet (<strong>AFFICHER CIBLE</strong>, <strong>STYLE DE CIBLE</strong>)</td></tr><tr><td></td><td>lr-supermodel</td><td>Jusqu'à 4</td><td></td></tr><tr><td>Namco System 246/256</td><td>pcsx2x6</td><td>2</td><td></td></tr><tr><td></td><td>play</td><td>1</td><td>Visée au curseur de la souris</td></tr><tr><td></td><td>teknoparrot</td><td>Jusqu'à 4</td><td></td></tr><tr><td>Namco 357/369</td><td>teknoparrot</td><td>2</td><td>Razing Storm, Deadstorm Pirates SE, Dark Escape 4D, Sailor Zombie (compatibles DemulShooter)</td></tr><tr><td>NES / Famicom</td><td>lr-fceumm, lr-mesen, lr-nestopia</td><td>1</td><td></td></tr><tr><td></td><td>mesen</td><td>1</td><td>Zapper sur le port 2 (<strong>PORT DU PISTOLET</strong> pour changer)</td></tr><tr><td></td><td>mednafen, jgenesis, bizhawk (NesHawk)</td><td>1</td><td></td></tr><tr><td>Philips CD-i</td><td>lr-zcdi</td><td>1</td><td>Peacekeeper, port 1</td></tr><tr><td>PlayStation</td><td>lr-mednafen_psx_hw, lr-pcsx_rearmed, lr-swanstation</td><td>Jusqu'à 4</td><td>GunCon ou Justifier (<strong>TYPE DE PISTOLET</strong>, lr-mednafen_psx_hw)</td></tr><tr><td></td><td>duckstation</td><td>2</td><td></td></tr><tr><td></td><td>mednafen</td><td>1</td><td></td></tr><tr><td>PlayStation 2</td><td>pcsx2</td><td>1</td><td></td></tr><tr><td>PlayStation 3</td><td>rpcs3</td><td>2 (GunCon 3), 1 (PS Move)</td><td></td></tr><tr><td>PSX Arcade</td><td>arcadeduck</td><td>Plusieurs</td><td></td></tr><tr><td>Saturn</td><td>lr-kronos, lr-mednafen_saturn, lr-ymir</td><td>Jusqu'à 4</td><td></td></tr><tr><td></td><td>kronos, mednafen, bizhawk (Saturnus)</td><td>1</td><td></td></tr><tr><td>Sega Chihiro</td><td>xemu-chihiro</td><td>2</td><td></td></tr><tr><td></td><td>cxbx, chihiro, chihiro-gun</td><td>1 (2 avec DemulShooter)</td><td></td></tr><tr><td></td><td>teknoparrot</td><td>Jusqu'à 4</td><td></td></tr><tr><td>Super Nintendo</td><td>lr-snes9x</td><td>1 (2 avec Justifiers)</td><td>Superscope, Justifier, M.A.C.S. Rifle ou Justifiers (<strong>TYPE DE PISTOLET</strong>)</td></tr><tr><td></td><td>lr-bsnes, lr-bsnes_hd_beta, lr-bsnes-jg, lr-mesen-s</td><td>1</td><td></td></tr><tr><td></td><td>snes9x</td><td>1 (2 avec 2 Justifiers)</td><td>Super Scope par défaut, Justifier pour les jeux qui l'utilisent (<strong>TYPE DE PISTOLET</strong>)</td></tr><tr><td></td><td>mesen</td><td>1</td><td>Super Scope sur le port 2 (<strong>PORT DU PISTOLET</strong> pour changer)</td></tr><tr><td></td><td>mednafen, jgenesis, bizhawk (BSNES, Snes9x)</td><td>1</td><td></td></tr><tr><td>TeknoParrot</td><td>teknoparrot</td><td>Jusqu'à 4</td><td></td></tr><tr><td>Wii</td><td>dolphin</td><td>1</td><td></td></tr><tr><td>Windows</td><td>Jeux compatibles DemulShooter</td><td>Jusqu'à 4</td><td>DemulShooter démarre automatiquement à partir de 2 pistolets</td></tr><tr><td>Xbox</td><td>cxbx</td><td>1</td><td></td></tr></tbody></table>

### DemulShooter

DemulShooter ajoute la gestion de plusieurs pistolets (et des sorties comme le recul) aux jeux et émulateurs qui ne savent pas gérer plusieurs pistolets seuls.

* **Model 2 (m2emulator)** et **jeux Windows** : DemulShooter démarre automatiquement quand 2 pistolets ou plus sont branchés. Réglez **UTILISER DEMULSHOOTER** sur **NON** pour le désactiver.
* **Flycast (Naomi, Naomi 2, Atomiswave), Demul, TeknoParrot, Chihiro (Cxbx)** : réglez **UTILISER DEMULSHOOTER** sur **OUI** dans les options **PISTOLETS** du système ou du jeu.
* **Linuxloader (Lindbergh)** : choisissez **DEMULSHOOTER** dans **PISTOLETS > OUTIL POUR GUNS** (voir la section U-Shoot ci-dessous).

RetroBat ne lance DemulShooter (et MameHooker avec lui) que si DemulShooter gère le jeu. Sinon, le jeu se lance normalement.

**Flycast** : DemulShooter ne gère que des jeux d'arcade Naomi et Atomiswave : Confidential Mission, The House of the Dead 2, Ninja Assault, Death Crimson OX, Lupin the Third: The Shooting, The Maze of the Kings, Ranger Mission, Sports Shooting USA, Extreme Hunting, Extreme Hunting 2 et SEGA Clay Challenge. Les options **UTILISER DEMULSHOOTER**, **SORTIR DES DONNÉES DE JEU**, **MODE VERBEUX** et **UTILISER MAMEHOOKER** de Flycast n'apparaissent que pour Naomi, Naomi 2 et Atomiswave. Sur Dreamcast, Flycast gère lui-même les pistolets.

**Installation** : DemulShooter s'installe depuis le store de RetroBat. S'il manque au lancement d'un jeu pour lequel il est activé, RetroBat propose de l'installer (paquet **DemulShooter**, groupe **Tools**, dépôt **Medias and Tools**). La fenêtre d'installation se pilote à la manette et affiche la progression. Si vous refusez, le jeu se lance sans DemulShooter. Le paquet se met ensuite à jour ou se désinstalle depuis le store ; un DemulShooter installé autrement n'est pas mis à jour par le store.

<div align="left"><figure><img src="../.gitbook/assets/image (882).png" alt=""><figcaption></figcaption></figure></div>

Pour les sorties (recul, lumières) avec MAME, Flycast (Naomi, Naomi 2, Atomiswave), Demul, Model 2, Supermodel, TeknoParrot et les jeux Windows, voir aussi l'option **UTILISER MAMEHOOKER**.

Odin et ArcadeDuck envoient leurs sorties avec l'option **SORTIES EXTERNES** (menu **CONTRÔLES**). Keisho pilote lui-même le moteur de recul des pistolets qui en ont un (**ACTIVER LE RECUL DU PISTOLET**, **PUISSANCE DU RECUL**).

### **U-Shoot**

U-Shoot est le successeur de DemulShooter, par le même auteur (argonlefou) : https://github.com/argonlefou/U-Shoot

Contrairement à DemulShooter, c'est U-Shoot qui lance l'émulateur. RetroBat prépare tout (configuration de l'émulateur, réglages d'U-Shoot), puis démarre le jeu par U-Shoot. Pour vous, rien ne change : lancement depuis RetroBat, sortie avec **HOTKEY + START**.

**Jeux** : pour l'instant, U-Shoot est proposé sur Lindbergh (émulateur Linuxloader) seulement, pour 8 jeux : 2 Spicy, Ghost Squad Evolution, The House of the Dead 4, The House of the Dead 4 Special, The House of the Dead EX, Let's Go Jungle!, Let's Go Jungle! Special et Rambo.

**Activation** : option **PISTOLETS > OUTIL POUR GUNS** de Linuxloader, qui remplace **UTILISER DEMULSHOOTER**. Les réglages faits avec l'ancienne option sont conservés.

<table><thead><tr><th width="217.75">Choix</th><th>Effet</th></tr></thead><tbody><tr><td><strong>AUTO</strong> (défaut)</td><td>Aucun outil : Linuxloader seul, un pistolet.</td></tr><tr><td><strong>DÉSACTIVÉ</strong></td><td>Aucun outil.</td></tr><tr><td><strong>DEMULSHOOTER</strong></td><td>DemulShooter, comme avant.</td></tr><tr><td><strong>U-SHOOT</strong></td><td>U-Shoot ; DemulShooter à la place si U-Shoot ne peut pas servir (voir ci-dessous).</td></tr></tbody></table>

<div align="left"><figure><img src="../.gitbook/assets/image (883).png" alt=""><figcaption></figcaption></figure></div>

**Installation** : comme DemulShooter, U-Shoot s'installe depuis le store de RetroBat au premier lancement qui en a besoin (paquet **U-Shoot**, dossier `system\tools\u-shoot`).

<div align="left"><figure><img src="../.gitbook/assets/image (884).png" alt=""><figcaption></figcaption></figure></div>

**Si U-Shoot ne peut pas servir** (pas installé, jeu inconnu d'U-Shoot), RetroBat utilise DemulShooter à la place, et rien si DemulShooter ne gère pas le jeu non plus.

**Pistolets seulement** : U-Shoot ne sert qu'avec des pistolets branchés. Sans pistolet, le jeu se lance par Linuxloader comme d'habitude.

**Contrôles** : U-Shoot gère jusqu'à 4 pistolets. Il suit les options pistolet de Linuxloader.

| Borne                                    | Avec U-Shoot                                                                         |
| ---------------------------------------- | ------------------------------------------------------------------------------------ |
| Visée et gâchette                        | Chaque pistolet (**INVERSER GÂCHETTE ET RECHARGE** inverse gâchette et rechargement) |
| Recharger                                | **MAPPING DU RECHARGEMENT**                                                          |
| Grenade, changement d'arme, pédale, rage | **MAPPING DU BOUTON DU PISTOLET**                                                    |
| Bouton d'action                          | **MAPPING DU BOUTON D'ACTION**                                                       |
| Crédit                                   | `5` / `6` (joueurs 3 et 4 : `7` / `8`)                                               |
| Start                                    | `1` / `2` (joueurs 3 et 4 : `3` / `4`)                                               |
| Test / Service                           | `0` / `9`                                                                            |
| Pédales de 2 Spicy                       | Flèches gauche / droite (joueur 1)                                                   |

Les boutons des pistolets qui envoient des touches du clavier (Sinden, Gun4IR…) fonctionnent aussi. **INVERSER LES INDEX DES PISTOLETS** échange les joueurs.

**Wiimote4Guns** : fonctionne avec U-Shoot en mode souris RawInput (UMDF2 / HIDMaestro, le mode par défaut, ou VMulti), pas en mode SendInput. Connectez les Wiimotes avant de lancer le jeu. Avec le mapping par défaut de Wiimote4Guns :

<table><thead><tr><th width="154">Wiimote</th><th>Avec U-Shoot</th></tr></thead><tbody><tr><td><strong>B</strong></td><td>Gâchette</td></tr><tr><td><strong>A</strong></td><td>Rechargement</td></tr><tr><td><strong>1</strong></td><td>Bouton du pistolet (grenade…)</td></tr><tr><td><strong>+</strong></td><td>Crédit du joueur (<code>5</code> pour le joueur 1, <code>6</code> pour le joueur 2…)</td></tr><tr><td><strong>−</strong></td><td>Start du joueur (<code>1</code> pour le joueur 1, <code>2</code> pour le joueur 2…)</td></tr></tbody></table>

**Limites** :

* pas de manette avec U-Shoot ;
* avec des Wiimotes sur DolphinBar (sans Wiimote4Guns), la croix ne sert pas pour le crédit et Start : utilisez le clavier ;
* 2 Spicy : calibrez les pistolets dans le menu de test du jeu (**ÉMULATION > DÉMARRER EN MODE TEST**).

**Sorties** (lampes, recul…) : options **SORTIR DES DONNÉES DE JEU** et **UTILISER MAMEHOOKER**, comme avec DemulShooter. **MODE VERBEUX** active le journal d'U-Shoot.

**Utilisateurs avancés** : le fichier `system\tools\ushoot.yml` associe un jeu RetroBat à un jeu U-Shoot quand les noms diffèrent (`romname:`), ou force un fichier de jeu U-Shoot (`template:`, nom d'un fichier de `system\tools\u-shoot\Data\Templates\Games`, sans `.xml`). Exemple :

```yaml
monjeu:
  romname: hotd4
```

## Mappage des boutons par émulateur

### RetroArch

<table><thead><tr><th width="326.5">Cores</th><th>Clic gauche</th><th>Clic droit</th><th>Clic milieu</th></tr></thead><tbody><tr><td>lr-cap32, lr-fceumm, lr-kronos, lr-mednafen_saturn, lr-stella, lr-ymir</td><td>Gâchette</td><td>Recharge</td><td>Start</td></tr><tr><td>lr-opera</td><td>Gâchette</td><td>Recharge</td><td>Option (Select)</td></tr><tr><td>lr-bsnes, lr-bsnes_hd_beta, lr-gearsystem, lr-genesis_plus_gx, lr-genesis_plus_gx_expanded, lr-genesis_plus_gx_wide, lr-mednafen_psx_hw, lr-mesen, lr-pcsx_rearmed, lr-snes9x, lr-swanstation</td><td>Gâchette</td><td>Aux A</td><td>Aux B</td></tr><tr><td>lr-fbneo, lr-flycast</td><td>Gâchette</td><td>Aux A</td><td>Start</td></tr><tr><td>lr-nestopia</td><td>Gâchette</td><td>Aux B</td><td>–</td></tr><tr><td>Autres cores (lr-bsnes-jg, lr-mame, lr-mame2003_plus, lr-mame2016, lr-mesen-s, lr-sm2, lr-supermodel, lr-vice, lr-zcdi)</td><td>Gâchette</td><td>Recharge</td><td>Aux A</td></tr></tbody></table>

* Clavier (joueur 1) : Start = **1**, Select = **5**, croix = flèches. Joueur 2 : **2** / **6**, etc.
* **BOUTON POUR RECHARGER** : la recharge passe sur le clic droit, et le bouton du clic droit passe sur le clic milieu.
* **MAPPING DES BOUTONS A/B** > **MANETTE GAUCHE/DROITE** : Aux A et Aux B sur les flèches gauche et droite (croix d'une Wiimote).
* **lr-sm2** (Model 2) : avec les pistolets activés, seul le pistolet déplace le viseur. Sans pistolet, on vise à la souris ou avec un stick (**VISÉE AU STICK**). Options : **AFFICHER CIBLE**, **MASQUER LE VISEUR INACTIF**, **MASQUER LE FLASH DES TIRS**.

### Autres émulateurs

<table><thead><tr><th width="194">Émulateur</th><th>Mappage</th></tr></thead><tbody><tr><td>MAME (mame64, groovymame)</td><td>Bouton 1 : clic gauche, Bouton 2 : clic droit, Bouton 3 : clic milieu. Start : 1 à 4, Crédit : 5 à 8</td></tr><tr><td>flycast</td><td>Gâchette : clic gauche, Recharge : clic droit, Start : clic milieu. Certains jeux Naomi/Atomiswave utilisent d'autres boutons (fichier <code>flycast_Arcade.yml</code>, option <strong>MAPPING DE LA SOURIS</strong>)</td></tr><tr><td>demul</td><td>Mappage de l'émulateur</td></tr><tr><td>m2emulator</td><td>Voir <a href="configuration-des-touches-specifique-par-emulateur/configuration-des-touches-m2emulator.md">Configuration des touches Model 2</a></td></tr><tr><td>supermodel</td><td>Gâchette : clic gauche, Tir hors écran (recharge) : clic droit</td></tr><tr><td>model3-vulkan</td><td><p>Gâchette : clic gauche, Tir hors écran (recharge) : clic droit, Start : 1 / 2, Crédit : 5 / 6.</p><p>Wiimote avec DolphinBar : croix droite = Start, croix gauche = Crédit (joueur 1, si le joueur 2 n'utilise pas aussi une DolphinBar)</p></td></tr><tr><td>keisho</td><td>Gâchette : clic gauche, Recharge : clic droit, Start : 1 / 2, Crédit : 5 / 6. Sans pistolet, le viseur s'affiche dans les jeux de tir et on vise à la souris ou avec un stick de la manette</td></tr><tr><td>odin (Brave Firefighters)</td><td><p>Eau (gâchette) : clic gauche, Brouillard : clic droit, Start : clic milieu. Sans pistolet, la souris vise pour le joueur 1.</p><p>Wiimote avec DolphinBar : croix droite = Start et croix gauche = Crédit (1re Wiimote), croix haut = Start et croix bas = Crédit (2e Wiimote)</p></td></tr><tr><td>teknoparrot</td><td>Par jeu, dans le fichier <code>teknoparrot.yml</code> (voir plus bas)</td></tr><tr><td>linuxloader</td><td>Gâchette : clic gauche, Recharge : clic droit, Bouton du pistolet : clic milieu, Action : touche 1. À modifier avec <strong>MAPPING DU RECHARGEMENT</strong>, <strong>MAPPING DU BOUTON DU PISTOLET</strong> et <strong>MAPPING DU BOUTON D'ACTION</strong></td></tr><tr><td>xemu-chihiro</td><td>Gâchette : clic gauche, deuxième bouton : clic droit, troisième bouton : clic milieu, recharge en tirant hors de l'écran. Start : 1 / 2, Crédit : 5 / 6</td></tr><tr><td>cxbx (Xbox, Chihiro)</td><td>Gâchette : clic gauche, Grip : clic droit, A : S, B : D, Start : 1, Back : 5</td></tr><tr><td>arcadeduck</td><td><p>Gâchette : clic gauche, Recharge : clic droit, Start : 1 à 4, Crédit : 5 à 8.</p><p>Wiimote avec DolphinBar : croix droite = Start et croix gauche = Crédit (1re Wiimote), croix haut = Start et croix bas = Crédit (2e Wiimote)</p></td></tr><tr><td>pcsx2 (PS2)</td><td>Gâchette : clic gauche, Tir hors écran : clic droit, Recalibrage : clic milieu, A : 1, B : 2, C : 3, Start : Entrée, Select : Retour arrière. À modifier avec <strong>MAPPING DES BOUTONS GUNCON</strong> et <strong>BOUTON DE CALIBRATION</strong></td></tr><tr><td>pcsx2x6 (Namco 246/256)</td><td>Gâchette : clic gauche, A : clic droit, Start : 1 / 2, Crédit : 5 / 6</td></tr><tr><td>play (Namco 246/256)</td><td>Gâchette : clic gauche, Pédale : clic droit, Start : 1, Crédit : 5 (joueur 1). Par jeu, dans les blocs <code>&#x3C;jeu>_gun</code> du fichier <code>play.yml</code></td></tr><tr><td>rpcs3</td><td><p>GunCon 3 : Gâchette : clic gauche.</p><p>PS Move (PS EYE) : mappage souris standard de RPCS3 ; le clic milieu est nécessaire pour passer l'écran de calibration (R1 peut aussi être utilisé)</p></td></tr><tr><td>duckstation</td><td>Gâchette : clic gauche, A : clic droit, B : clic milieu, Tir hors écran : 1 (J1) / 2 (J2). A/B à modifier avec <strong>MAPPING DES BOUTONS A/B</strong></td></tr><tr><td>mednafen</td><td><p>NES Zapper : Gâchette : clic gauche, Tir loin : clic droit.</p><p>PSX GunCon : Gâchette : clic gauche, A : clic droit, B : clic milieu, Tir hors écran : Espace.</p><p>PSX Justifier : Gâchette : clic gauche, O : clic droit, Start : clic milieu, Tir hors écran : Espace.</p><p>SNES Super Scope : Gâchette : clic gauche, Curseur : clic droit, Turbo : clic milieu, Tir hors écran : Espace.</p><p>Saturn : Gâchette : clic gauche, Tir hors écran : clic droit, Start : clic milieu</p></td></tr><tr><td>mesen</td><td>NES Zapper et SMS Light Phaser : Tir : clic gauche, Tir hors écran : clic droit. SNES Super Scope : Tir : clic gauche, Curseur : clic droit, Turbo : clic milieu</td></tr><tr><td>jgenesis</td><td>NES Zapper : Tir : clic gauche, Tir hors écran : clic droit. SNES Super Scope : Tir : clic gauche, Curseur : clic droit, Pause : clic milieu</td></tr><tr><td>bizhawk</td><td><p>NES Zapper et SMS Light Phaser : Gâchette : clic gauche.</p><p>SNES Super Scope : Gâchette : clic gauche, Curseur : clic milieu, Turbo : clic droit.</p><p>Saturn : Gâchette : clic gauche, Tir hors écran : clic droit, Start : clic milieu</p></td></tr><tr><td>snes9x</td><td>Mappage de l'émulateur pour le Super Scope / Justifier</td></tr><tr><td>kronos</td><td>Gâchette : clic gauche, Start : clic droit</td></tr><tr><td>amiberry</td><td>Bouton du crayon optique : clic gauche</td></tr><tr><td>dolphin (Wii)</td><td>B : clic gauche, A : clic droit, Secouer : clic milieu, 1 : touche 1, 2 : touche 5, + : Entrée, − : Retour arrière. Certains jeux utilisent un autre mappage, défini dans <code>gamesdb.xml</code></td></tr></tbody></table>

### Fichier de mappage TeknoParrot

Le mappage pistolet de chaque jeu TeknoParrot est défini dans `system\resources\inputmapping\teknoparrot.yml`. Pour le modifier, copiez le fichier dans `user\inputmapping\teknoparrot.yml` et modifiez la copie : elle est lue en priorité et n'est pas écrasée par les mises à jour de RetroBat.

Dans ce fichier, les boutons du pistolet sont déclarés avec `mouseleft`, `mousemiddle`, `mouseright`, `button4`, `button5`, et les touches du clavier avec `kb_` suivi de la touche (ex. `kb_5`).
