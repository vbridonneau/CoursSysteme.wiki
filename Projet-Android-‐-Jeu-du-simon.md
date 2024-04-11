## Jeu Simon

On souhaite reproduire sous android le jeu de mémorisation Simon.
Il s'agit de répéter une séquence aléatoire de plus en plus longue de couleurs et de sons.

Vous trouverez un simon en ligne ici : [https://www.memozor.com/fr/jeux-du-simon/jeu-du-simon](https://www.memozor.com/fr/jeux-du-simon/jeu-du-simon)

### Mise en forme du jeu
Ce jeu à coder sous Android doit comporter deux activités :
  
  - la page de titre avec deux boutons : jouer et quitter, ainsi que l'affichage des trois meilleurs scores avec les noms des joueurs.
  - une seconde page permettant de jouer à Simon : 4 pavés de couleurs (sous la forme que vous voudrez) et un affichage du score en temps réel. 


### Gameplay
  - Vous utiliserez l'écran tactile de votre téléphone pour appuyer sur les bonnes couleurs. La couleur devra être intensifiée lors de l'appui, accompagné d'un son particulier (différent pour chaque couleur).
  - La séquence doit devenir plus rapide à mesure que le score augmente.

#### Ressources sonores et classes utiles
  - Vous pouvez utiliser les fichiers de sonorisation donnés ici. Ainsi que la classe SoundManager.
  - Vous utiliserez la classe *SharedPreferences* pour garder en mémoire les trois scores (et les trois noms).