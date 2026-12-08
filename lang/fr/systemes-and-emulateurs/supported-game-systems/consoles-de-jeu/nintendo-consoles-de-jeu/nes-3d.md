---
description: Nintendo / GeoStudio
---

# NES 3D

![](../../../../.gitbook/assets/3dsen.png)

## Présentation

**3DSen** (Geod Studio) est un émulateur NES qui affiche les jeux en 3D : chaque décor et chaque sprite reçoivent un volume, avec une caméra réglable et des effets de lumière. Chaque jeu demande un profil 3D préparé par l'auteur : seule une liste de jeux est compatible, chacun repéré par un numéro (ID).

{% embed url="https://geod.itch.io/3dsenpc" %}

{% hint style="warning" %}
3DSen est un logiciel payant : il n'est pas fourni avec RetroBat.
{% endhint %}

{% embed url="http://www.geodstudio.net" %}

## En bref

<table><thead><tr><th width="276.5"></th><th></th></tr></thead><tbody><tr><td><strong>Dossier des jeux</strong></td><td><code>roms\nes3d</code></td></tr><tr><td><strong>Extensions</strong></td><td>.3dsen</td></tr><tr><td><strong>Émulateur par défaut</strong></td><td>3dsen</td></tr><tr><td><strong>BIOS</strong></td><td>Aucun</td></tr><tr><td><strong>Configuration des manettes</strong></td><td>Non, à faire dans 3DSen</td></tr><tr><td><strong>Sauvegardes instantanées</strong></td><td>Non</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Non</td></tr><tr><td><strong>Jeu en réseau</strong></td><td>Non</td></tr></tbody></table>

## Quel émulateur choisir ?

<table><thead><tr><th width="137.75">Émulateur</th><th width="153.5">Pour qui ?</th><th width="168">Points forts</th><th>Limites</th></tr></thead><tbody><tr><td><strong>3dsen</strong> (défaut)</td><td>Possesseurs de 3DSen</td><td>Jeux NES en 3D.</td><td>Logiciel payant, liste de jeux limitée, manettes à régler dans 3DSen.</td></tr></tbody></table>

## Installation

1. Achetez 3DSen et installez-le dans le dossier `emulators\3dsen` de RetroBat.
2. Installez le système NES 3D depuis le store de RetroBat.
3. Placez les ROM NES des jeux compatibles dans `roms\nes`.
4. Créez un fichier `.3dsen` par jeu dans `roms\nes3d` (voir [**Quel format de jeu ?**](nes-3d.md#quel-format-de-jeu)).
5. Liez chaque jeu à sa ROM dans 3DSen (voir [**Lier les jeux à leur ROM**](nes-3d.md#lier-les-jeux-a-leur-rom)).

## BIOS

Aucun BIOS n'est nécessaire.

## Quel format de jeu ?

Un jeu NES 3D est un fichier texte `.3dsen` dans `roms\nes3d`. Il contient deux lignes :

1. le chemin de l'exécutable de 3DSen, à partir du dossier `emulators` ;
2. l'ID du jeu dans 3DSen (voir [**Liste des jeux compatibles**](nes-3d.md#liste-des-jeux-compatibles)).

Exemple pour Super Mario Bros. (ID 37), `Super Mario Bros.3dsen` :

```
\3dsen\3dSen.exe
-id=37
```

<div align="left"><figure><img src="../../../../.gitbook/assets/image (900).png" alt=""><figcaption></figcaption></figure></div>

{% hint style="info" %}
L'équipe RetroBat a préparé un pack de fichiers `.3dsen` pour tous les jeux compatibles (au 01/10/2022), ainsi qu'un fichier JSON qui associe chaque ID à sa ROM (noms du set No-Intro). Il est disponible dans la section **Téléchargements** du site de RetroBat.
{% endhint %}

## Contrôles

RetroBat ne configure pas les manettes de 3DSen : réglez-les une fois dans les options de 3DSen. Les contrôles sont ceux de la NES.

<table><thead><tr><th width="231.5">Raccourci</th><th>Action</th></tr></thead><tbody><tr><td>HOTKEY + START</td><td>Quitter 3DSen et revenir à RetroBat</td></tr></tbody></table>

## Dossiers

<table><thead><tr><th width="264">Contenu</th><th>Dossier</th></tr></thead><tbody><tr><td>Exécutable de 3DSen</td><td><code>emulators\3dsen</code></td></tr><tr><td>ROM NES des jeux</td><td><code>roms\nes</code></td></tr><tr><td>Liens entre les ID et les ROM (<code>rom.json</code>)</td><td><code>%USERPROFILE%\AppData\LocalLow\Geod Studio\3dSen</code></td></tr></tbody></table>

## Guides

### Lier les jeux à leur ROM

3DSen doit savoir quelle ROM correspond à chaque ID. Ce lien se fait une seule fois, dans 3DSen :

1. Lancez 3DSen depuis le dossier `emulators\3dsen`.
2. Double-cliquez sur un jeu de la liste.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (901).png" alt=""><figcaption></figcaption></figure></div>

3. Choisissez la ROM du jeu dans `roms\nes`.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (899).png" alt=""><figcaption></figcaption></figure></div>

### Liste des jeux compatibles

<table><thead><tr><th width="185.25">ID</th><th>Jeu</th></tr></thead><tbody><tr><td>1</td><td>Arkanoid</td></tr><tr><td>2</td><td>Balloon Fight</td></tr><tr><td>3</td><td>Batman</td></tr><tr><td>4</td><td>Battle Kid</td></tr><tr><td>5</td><td>Battle City</td></tr><tr><td>6</td><td>Bomberman</td></tr><tr><td>7</td><td>Castlevania</td></tr><tr><td>8</td><td>Circus Charlie</td></tr><tr><td>9</td><td>Contra</td></tr><tr><td>10</td><td>Digdug</td></tr><tr><td>11</td><td>Donkey Kong</td></tr><tr><td>12</td><td>Donkey Kong 3</td></tr><tr><td>13</td><td>Donkey Kong Jr</td></tr><tr><td>14</td><td>Dr Mario</td></tr><tr><td>15</td><td>Duck Hunt</td></tr><tr><td>16</td><td>Elevator Action</td></tr><tr><td>17</td><td>Excitebike</td></tr><tr><td>18</td><td>Galaga</td></tr><tr><td>19</td><td>Gyromite</td></tr><tr><td>20</td><td>Hogan's Alley</td></tr><tr><td>21</td><td>Ice Climber</td></tr><tr><td>22</td><td>Journey To Silius</td></tr><tr><td>23</td><td>Shadow Of Ninja / Kage</td></tr><tr><td>24</td><td>Kungfu / Spartan X</td></tr><tr><td>25</td><td>Legacy Of The Wizard</td></tr><tr><td>26</td><td>Legend Of Kage</td></tr><tr><td>27</td><td>Lode Runner</td></tr><tr><td>28</td><td>Mappy</td></tr><tr><td>29</td><td>Mario Bros.</td></tr><tr><td>30</td><td>Mega Man 1</td></tr><tr><td>31</td><td>Mega Man 2</td></tr><tr><td>32</td><td>Metroid</td></tr><tr><td>33</td><td>Pacman</td></tr><tr><td>34</td><td>Popeye</td></tr><tr><td>35</td><td>Road Fighter</td></tr><tr><td>36</td><td>Super Bat Puncher</td></tr><tr><td>37</td><td>Super Mario Bros.</td></tr><tr><td>38</td><td>Tetris - Nintendo</td></tr><tr><td>39</td><td>Tetris - Tengen</td></tr><tr><td>40</td><td>Urban Champion</td></tr><tr><td>41</td><td>Wrecking Crew</td></tr><tr><td>42</td><td>Yie Ar Kungfu</td></tr><tr><td>43</td><td>Bubble Bobble</td></tr><tr><td>44</td><td>Wild Gun Man</td></tr><tr><td>45</td><td>Legend Of Zelda</td></tr><tr><td>46</td><td>Zooming Secretary</td></tr><tr><td>47</td><td>2D Mode</td></tr><tr><td>48</td><td>City Connection</td></tr><tr><td>49</td><td>Micro Mages</td></tr><tr><td>50</td><td>TwinBee</td></tr><tr><td>51</td><td>Pinball</td></tr><tr><td>52</td><td>Flappy Bird</td></tr><tr><td>53</td><td>Flappy Bird FPV</td></tr><tr><td>54</td><td>Shatterhand</td></tr><tr><td>55</td><td>Super Mario Bro. 3</td></tr><tr><td>56</td><td>Goonies</td></tr><tr><td>57</td><td>Pooyan</td></tr><tr><td>58</td><td>Chip &#x26; Dale Rescue Ranger</td></tr><tr><td>59</td><td>Duck Tales</td></tr><tr><td>60</td><td>Adventures of Lolo</td></tr><tr><td>61</td><td>Antarctic Adventure</td></tr><tr><td>62</td><td>Clu Clu Land</td></tr><tr><td>63</td><td>Spy Hunter</td></tr><tr><td>64</td><td>Mega Man 3</td></tr><tr><td>65</td><td>Ghosts N Goblins</td></tr><tr><td>66</td><td>Adventures Of Lolo 2</td></tr><tr><td>67</td><td>Adventures Of Lolo 3</td></tr><tr><td>68</td><td>Duck Tales 2</td></tr><tr><td>69</td><td>Adventure Island</td></tr><tr><td>70</td><td>Snow Brothers</td></tr><tr><td>71</td><td>Jackie Chan's Action KungFu</td></tr><tr><td>72</td><td>Depths</td></tr><tr><td>73</td><td>Zelda II: The Adventure of Link</td></tr><tr><td>74</td><td>Castlevania II: Simon's Quest</td></tr><tr><td>75</td><td>Solomon's Key</td></tr><tr><td>76</td><td>Fire 'n Ice</td></tr><tr><td>77</td><td>Final Fantasy</td></tr><tr><td>78</td><td>Dragon Warrior I</td></tr><tr><td>79</td><td>Dragon Warrior II</td></tr><tr><td>80</td><td>Felix the Cat</td></tr><tr><td>81</td><td>Gradius</td></tr><tr><td>82</td><td>Burger Time</td></tr><tr><td>83</td><td>Life Force</td></tr><tr><td>84</td><td>Ninja Gaiden III</td></tr><tr><td>85</td><td>Blaster Master</td></tr><tr><td>86</td><td>Super Spike V'Ball</td></tr></tbody></table>

## Problèmes connus

<table><thead><tr><th width="289">Problème</th><th>Solution</th></tr></thead><tbody><tr><td>Rien ne se lance</td><td>3DSen n'est pas dans <code>emulators\3dsen</code>, ou la première ligne du <code>.3dsen</code> ne correspond pas au nom de l'exécutable.</td></tr><tr><td>3DSen s'ouvre sur sa liste de jeux</td><td>Le jeu n'est pas lié à sa ROM : voir <a href="nes-3d.md#lier-les-jeux-a-leur-rom"><strong>Lier les jeux à leur ROM</strong></a>.</td></tr><tr><td>La manette ne fait rien</td><td>Réglez la manette dans les options de 3DSen.</td></tr></tbody></table>

<figure><img src="../../../../.gitbook/assets/UEfJvcM.png" alt=""><figcaption></figcaption></figure>

