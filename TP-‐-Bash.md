# TP - Bash

L'objectif de ce TP est de manipuler et exécuter des instuctions shell.
Nous allons

## Echauffement

### Dénombrement des paramètres

## Exercices

### Recherches de fichier avec `find`

Notre objectif est de créer un script bash permettant de supprimer tous les fichiers objets produit par `gcc` à partir d'un `.c` (avec l'extension ``.o``) depuis un répertoire avec la commande ``find``.

### Extraction de donnée

L'objectif est ici de manipuler les données d'un fichier afin d'en extraire certaines informations.
On se propose ici de manipuler le contenue de fichiers au format ``csv`` (Comma Separated Value).
Ces fichiers contiennent des données sous formes de colonnes, chacune étant séparée par des virgules ','.
La première ligne sert à nommer les colonnes afin de leur donner un sens.
Les lignes suivantes correspondent aux données.
Voici un exemple de fichier donnant des villes ainsi que leur département (les données proviennent du site [suivant](https://pixees.fr/informatiquelycee/n_site/nsi_prem_csv.html)) : 
```csv
dep,nom,cp,nb_hab_2010,nb_hab_1999,nb_hab_2012,dens,surf,long,lat,alt_min,alt_max
1,Ozan,1190,618,469,500,93,6.6,4.91667,46.3833,170,205
1,Cormoranche-sur-Saône,1290,1058,903,1000,107,9.85,4.83333,46.2333,168,211
1,Plagne,1130,129,83,100,20,6.2,5.73333,46.1833,560,922
1,Tossiat,1250,1406,1111,1400,138,10.17,5.31667,46.1333,244,501
```
Notre objectif va être de créer un script capable d'extraire le nom des villes et de compter combien il en existe respectant certaines conditions.
Notre script devra prendre exactement deux paramètres, le fichier contenant les villes ainsi que le motif à rechercher, et afficher dans le terminal le nombre de ville respectant ce motif.

1. Créez un script bash `recherche.sh`. Dans ce script, vous commencerez par récupérer les deux paramètres en vous assurant au préalable que l'utilisateur à bien passer exactement deux paramètres.
Vous stockerez le premier paramètre dans une variable ``fichier`` et le second dans une variable `motif`.

Nous allons maintenant extraire le nom des villes et les placer dans un fichier `tmpVilles.csv`.

2. Ajoutez à votre script une commande bash permettant de récupérer le nom des villes.
Pour vous aidez, vous pourrez utiliser le fait que dans ce fichier, le nom des villes est dans la deuxième colonne et que le séparateur de donnée est la virgule `,`.
Votre commande devra utiliser les commandes `cat`  et ``cut`` ainsi qu'au moins une pipeline `|`.
Redirigez la sortie de votre commande dans le fichier `tmpVilles.csv` en utilisant le caractère `>`. 

Maintenant que l'on a récupéré le noms des villes dans un fichier, il ne nous reste plus qu'à rechercher le motif dans le nouveau fichier.

3. En utilisant les commandes `grep` et `wc`, écrivez une commande qui compte le nombre de fois que le motif passé en paramètre est trouvé dans le nom des villes.
Stockez le résultat de cette commande dans une variable villeMotif et affichez ensuite la valeur de cette variable dans le terminal avec la commande `echo`.

<h4>Test</h4>

Testez votre script pour chercher :

1. Le nombre de villes commençant par la lettre ``S``
2. Le nombre de villes finissant par la lettre ``e``
3. Le nombre de ville commençant par une lettre entre ``A`` et ``E`` et/ou finissant par la lettre ``s``. 

- Bonus : réécrivez votre script en une commande bash. Vous n'avez pas besoin de stocker les villes dans un fichier temporaire.