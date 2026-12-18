# Solarus

<div align="left"><figure><img src="../../../.gitbook/assets/image (948).png" alt=""><figcaption></figcaption></figure></div>

## Présentation

**Solarus** est un moteur libre pour créer des jeux d'action-aventure en 2D, dans l'esprit des Zelda de la Super Nintendo. Créé en 2011, il a servi à des jeux amateurs comme **The Legend of Zelda: Mystery of Solarus DX** ou **Tunics!**, et à des jeux commerciaux comme **Ocean's Heart**.

Un jeu Solarus s'appelle une « quête ». Beaucoup de quêtes gratuites se téléchargent sur le site de Solarus.

{% embed url="https://www.solarus-games.org/fr" %}

## En bref

<table><thead><tr><th width="280.25"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\solarus</code></td></tr><tr><td><strong>Extensions</strong></td><td>.solarus .zip</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>solarus</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non (le moteur gère lui-même la manette)</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="129">Émulateur</th><th width="157.75">Pour qui ?</th><th>Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>solarus</strong> (défaut)</td><td>Tout le monde</td><td>Solarus 1.6 : lance la plupart des quêtes existantes.</td><td>Ne lance pas les quêtes faites pour Solarus 2.</td></tr><tr><td><strong>solarus2</strong></td><td>Quêtes récentes</td><td>Solarus 2 : nouvelles fonctions du moteur, START pour la pause.</td><td>Certaines quêtes faites avant Solarus 2 ne fonctionnent pas correctement.</td></tr></tbody></table>

**En cas de doute, gardez solarus**, et passez à **solarus2** pour une quête qui le demande.

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

<table><thead><tr><th width="150.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.solarus</strong></td><td>La quête dans une archive. Format habituel de distribution.</td></tr><tr><td><strong>.zip</strong></td><td>La quête dans une archive zip. Le fichier <code>quest.dat</code> doit être à la racine de l'archive.</td></tr></tbody></table>

Beaucoup de quêtes sont fournies dans un fichier `data.solarus` : renommez-le avec le nom du jeu (par exemple `Mystery of Solarus DX.solarus`).

## Contrôles

RetroBat ne configure pas la manette : Solarus la lit lui-même. Par défaut, le moteur utilise les touches ci-dessous (manette de type Xbox) ; beaucoup de quêtes ont leur propre menu pour changer les touches, souvent dans le menu pause.

| Commande du jeu            | solarus (1.6) | solarus2 (2.0) | Clavier |
| -------------------------- | ------------- | -------------- | ------- |
| Déplacement                | Stick gauche  | Stick gauche   | Flèches |
| Action (parler, soulever…) | SUD           | EST            | Espace  |
| Attaque (épée)             | EST           | SUD            | C       |
| Objet 1                    | OUEST         | OUEST          | X       |
| Objet 2                    | NORD          | NORD           | V       |
| Pause                      | L1            | START          | D       |

### Raccourcis

<table><thead><tr><th width="220.25">Action</th><th>Manette</th></tr></thead><tbody><tr><td>Quitter le jeu</td><td>HOTKEY + START</td></tr></tbody></table>

## Options utiles

Dans les options avancées du système ou du jeu :

* **DÉCORATIONS**, **SHADERS**, **TATOUAGE** : bezels, shaders et tatouage, comme pour les autres systèmes.
* **VIDÉO > RÉSOLUTION DE L'ÉCRAN**, **FORCER PLEIN ÉCRAN**, **INDEX DE L'ÉCRAN** : résolution, plein écran, écran utilisé.

## Dossiers

<table><thead><tr><th width="311.5">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Sauvegardes et réglages des quêtes</td><td><code>%USERPROFILE%\.solarus\&#x3C;dossier de la quête></code></td></tr></tbody></table>

Le nom du dossier de la quête est choisi par son auteur. Pour ouvrir `%USERPROFILE%`, tapez-le dans la barre d'adresse de l'Explorateur Windows.

## Problèmes connus

<table><thead><tr><th width="369">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>La quête ne démarre pas avec solarus, ou un message parle de la version de Solarus</td><td>La quête est faite pour Solarus 2 : choisissez <strong>solarus2</strong> dans les options du jeu.</td></tr><tr><td>Comportement étrange avec solarus2</td><td>La quête a été faite pour Solarus 1.6 : revenez à <strong>solarus</strong>.</td></tr><tr><td>La manette ne répond pas ou les boutons ne conviennent pas</td><td>Changez les touches dans le menu de la quête, s'il en a un, ou jouez au clavier.</td></tr></tbody></table>
