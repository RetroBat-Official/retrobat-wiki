# Problèmes connus et solutions

Cette section est mise à jour fréquemment, elle contient des solutions / fix temporaires pour les problèmes particuliers en attendant une mise à jour de version RetroBat.

{% hint style="danger" %}
Attention, les solutions ci-dessous ne sont compatibles uniquement avec la dernière version de RetroBat.
{% endhint %}

## Demander de l'aide : le fichier de support

Pour demander de l'aide à l'équipe RetroBat (Discord, forum), joignez un fichier de support à votre message. Il contient les journaux de RetroBat et des émulateurs, les fichiers de configuration et les informations système. Les mots de passe et les jetons sont masqués.

Deux façons de le créer :

* depuis RetroBat : **MENU PRINCIPAL > PARAMÈTRES SYSTÈME > OPTIONS DÉVELOPPEUR > CRÉER UN FICHIER DE SUPPORT** (menu visible avec l'interface complète) ;
* si RetroBat ne démarre plus : double-cliquez sur `retrobat-support.exe`, dans le dossier `emulationstation` de RetroBat. L'Explorateur s'ouvre ensuite sur le fichier créé.

Le fichier est créé dans le dossier `saves`, sous le nom `retrobat-support-AAAAMMJJ-HHMM.zip` (date et heure de création). Créez-le juste après le problème, pour que les journaux le contiennent.

<div align="left"><figure><img src="../.gitbook/assets/image (881).png" alt=""><figcaption></figcaption></figure></div>

## EmulationStation affiche un écran noir, se fige ou s'affiche mal sur un PC portable avec deux cartes graphiques

Sur certains PC portables avec un GPU intégré (Intel / AMD) et un GPU dédié (NVIDIA / AMD), EmulationStation peut afficher un écran noir, se figer ou mal s'afficher. Demandez à Windows de lancer EmulationStation sur le GPU dédié :

1. Ouvrez les **Paramètres** Windows > **Système > Affichage > Graphiques**.
2. Cliquez sur **Parcourir** et choisissez `RetroBat\emulationstation\emulationstation.exe`.
3. Cliquez sur **Options**, choisissez **Hautes performances** (votre GPU dédié), puis **Enregistrer**.
4. Relancez RetroBat.

Si un émulateur a le même problème, faites de même avec son exe (dans `RetroBat\emulators\<émulateur>`).

{% hint style="info" %}
**Astuce :** le choix du GPU peut aussi se faire dans l'application du pilote graphique, et un réglage fait là peut passer avant celui de Windows.

* **Panneau de configuration NVIDIA** : **Gérer les paramètres 3D > Paramètres de programme**, ajoutez `emulationstation.exe`, réglez **Processeur graphique préféré** sur **Processeur NVIDIA haute performance**.
* **AMD Software** : les anciennes versions (Radeon Settings) ont une page **Graphiques commutables** ; les versions récentes utilisent le réglage Windows ci-dessus.
{% endhint %}

## Fichier es\_input "propre"

Si vous rencontrez des problèmes de configuration de vos manettes ou que ces dernières fonctionnent bizaremment, vous pouvez copier le fichier ci-dessous dans le dossier `retrobat\emulationstation\.emulationstation` afin de réinitialiser la configuration de vos manettes.

Il faudra à nouveau configurer vos manettes une à une mais cela peut corriger certains problèmes.

{% file src="../.gitbook/assets/es_input.cfg" %}

## Problèmes graphiques dans l'interface RetroBat

Si vous disposez d'une ancienne carte graphique non compatible avec les dernières version de OpenGL, il est possible que l'interface RetroBat soit corrompue ou que celle-ci ne démarre pas.

Pour résoudre ce problème, il est possible de forcer RetroBat à utiliser un affichage compatible avec la version OpenGL 2.1.

Ouvrir le fichier **retrobat.ini** situé à la racine de votre installation RetroBat et mettre la valeur suivante à 1:

<div align="left"><figure><img src="https://i.imgur.com/fqv5SM1.png" alt=""><figcaption></figcaption></figure></div>

Sauvegarder le fichier et démarrer RetroBat.

Ce paramétrage est également accessible dans **BatGUI**:

<div align="left"><figure><img src="https://i.imgur.com/5aJ94sX.png" alt=""><figcaption></figcaption></figure></div>
