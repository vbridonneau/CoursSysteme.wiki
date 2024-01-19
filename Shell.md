# Shell

Le rôle du shell est de fournir une interface utilisateur afin de pouvoir lancer des commandes et naviguer dans le système de fichier.

## Interface utilisateur

### Différents types d'interpréteur

Il existe différents interpréteurs shell.
Par défaut, les systèmes basés sur Linux et Unix utilisent `bash`, mais il en existe bien d'autres.

| Nom  | Description                                |
| ---- | ------------------------------------------ |
| sh   | conforme au normes POSIX (donc portable)   |
| bash | surcouche de sh (configurable par exemple) |
| zsh  | shell du domaine public                    |

Par la suite nous verrons comment exécuter et écrire des scripts et commandes en `bash`.

### Interpréteur Bash

L'interpréteur bash permet d'écrire du code shell afin de lancer des commandes dans le terminal.
Il est possible de le configurer afin de changer par exemple le prompt :

```bash
export PS1="\[\e[31m\][\[\e[m\]\[\e[38;5;172m\]\u\[\e[m\]@\[\e[38;5;153m\]\h\[\e[m\] \[\e[38;5;214m\]\W\[\e[m\]\[\e[31m\]]\[\e[m\]\\$ "
```

Le fichier `.bashrc` situé dans le répertoire `~/` permet de configurer l'interpréteur bash.
Dans ce fichier on retrouve entre autre des variables d'environnements et des alias afin de configurer `bash`.
Entre autres choses, on trouve des alias comme :

```bash
alias ls='ls --color=auto'
```

Les alias sont des raccourcis sur des commandes.

## Combinaison de commande avec les `pipes`

Il est possible de rediriger la sortie d'une commande vers l'entrée d'une seconde commande.

```bash
commande1 | commande2
```

Un exemple d'utilisation serait de faire du traitement de texte.
Par exemple, en supposant qu'un fichier contienne les informations suivantes :

```csv
nom,dateDeNaissance,villeDeNaissance
Alice,10/05/1997,Le Havre
Bob,11/06/1993,Rouen
...
```

Si l'on souhait extraire de ce fichier uniquement le nom des personnes ainsi que leur ville de naissance, on pourra écrire :

```bash
cat fichier | cut -d',' -f1,3
```

## Variables

Les variables en bash servent à stocker des valeurs, soit des résultats de commandes ou des nombres.
Pour créer une variables, on procède de la manière suivante :

```bash
MA_VARIABLE=valeur
```

**Note :** attention, il faut absolument que le symbole `=` soit collé au nom de la variable et à la valeur que l'on souhaite lui affecter.

Il est possible d'effectuer et de manipuler des variables shell.

### Opérations arithmétiques

Pour effectuer des opérations arithmétiques sur des variables shelld, il suffit de les mettre à l'intérieur de `$(())` ou `$[]`.
Voici quelques exemples :

```bash
CPT=$((CPT + 1))
MULTIPLICATION=$[4 * 2]
```

**Note :** il est impossible de faire des divisions et d'obtenir des résultats sous forme de nombres flotants en bash avec l'opérateur `/`.
Pour pallier le problème, on peut soit utiliser la commande `bc` ou d'utiliser la commande `python3 -c`.

### Manipulation dans des chaines de caractères

Il est possible de manipuler des variables shell avec des chaines de caractères.
Pour pouvoir utiliser une variable dans une chaine de caractère, on utilisera les `"` et pas les `'` :

```bash
x=42
echo "Valeur de x : $x" # Affichera : Valeur de x : 42
echo 'Valeur de x : $x' # Affichera : Valeur de x : $x
```

### Variables variables d'environnements

Les variables d'environnements sont des variables spéciales auxquelles on peut accéder depuis un script bash ou un programme C sans avoir à besoin de les définirs.
Elles contiennent des valeurs de configurations déclarées dans des fichiers parcourus lors du lancement de bash ou lors de l'appel à la commande `source` sur un fichier contant des déclaration de telles variables.
Elles sont accessibles via la commande `env`.
Parmis elles on trouve :

| Nom  |                          Description                          |
| ---- | :-----------------------------------------------------------: |
| USER |                     nom de l'utilisateur                      |
| PATH | ensemble des chemins de réperotires contenant des exécutables |
| LANG |               langue utilisée pour afficher des               |
| PWD  |             chemin absolu du répertoire courrant              |
| HOME |                  chemin absolu vers le home                   |

Il est enfin possible de convertir une variable en variable d'environnement avec la commande `export`, comme dans l'exemple qui suit :

```bash
export LANG=fr_FR.utf8
```

Il est également possible de faire l'opération inverse :

```bash
export -n MA_VARIABLE
```

## Scripts bash

### Paramètres

Comme pour des programmes C, il est également possible de paramétrer des scripts bash :

```bash
bash monScript.sh arg1 arg2 ...
```

Il est possible d'accéder à la valeur des arguments dans un script grace au symbole $ suivit de l'indice de l'argument.
Par exemple on pourra écrire :

```bash
nomDuProgramme=$0
arg1=$1
arg2=$2
#...
arg9=$9
```

Il n'est cependant pas possible d'accéder au dixième argument en écrivant $10.
Pour pouvoir y accéder, il faudra appeler la commande `shift` qui a pour effet de décaler de 1 les arguments.
Ainsi, après un appel à `shift`, $1 aura la valeur du second argument et $9 celle du dixième.

### Variables spéciales

Certaines métadonnées d'un script peuvent être accessibles comme par exemple :

| Nom | Description                                      |
| --- | ------------------------------------------------ |
| $?  | statut renvoyé par la dernière commande exécutée |
| $@  | liste des arguments d'un script                  |
| $\* | similaire à $@                                   |
| $#  | nombre d'arguments passés à un script bash       |

### Boucles

Les boucles permettent d'itérer sur une séquence d'instructions. En Bash, les boucles les plus couramment utilisées sont la boucle `for` et la boucle `while`.

La boucle `for` fonctionne comme suit :

```bash
for variable in commande
do
    # des choses à faire
done
```

Par exemple, si on veut parcourir tous les fichiers d'un répertoire, on peut écrire :

```bash
for variable in `ls`
do
    # des choses à faire
done
```

La boucle `while` s'utilise d'une façon similaire :

```bash
while condition
do
    # Commandes
done
```

### Conditions

Les conditions permettent d'exécuter des blocs de code en fonction d'une condition spécifique. Les structures de contrôle utilisées en bash sont `if`, `elif` et `else`.
Elles s'utilisent comme suit :

```bash
if test1
then # Mot clé necessaire
    # Liste d'instructions
elif test2 # Equivalent à un else if
then
    # Liste d'instructions
else
    # Liste d'instructions
fi
```

Pour réaliser des tests de comparaison en bash, on utilise la syntaxe `[ arg1 op arg2 ]` ou `[ op arg2 ]`.
Pour faire des comparaisons entre des nombres, les opérateurs sont les suivants :

| Opérateur | Description                                                             | Exemple       |
| --------- | ----------------------------------------------------------------------- | ------------- |
| -eq       | vérifie si deux nombres sont égaux                                      | [ $n -eq 0 ]  |
| -ne       | vérifie si deux nombres sont différents                                 | [ $n -ne $m ] |
| -lt       | vérifie si le premier argument est strictement plus petit que le second | [ $a -lt $b ] |
| -gt       | vérifie si le premier argument est strictement plus grand que le second | [ $a -gt $b ] |
| -le       | vérifie si le premier argument est inférieur ou égal au second          | [ $a -le $b ] |
| -ge       | vérifie si le premier argument est supérieur ou égal au second          | [ $a -ge $b ] |

On trouve également quelques opérations sur les fichiers :

| Opérateur | Description                                                           | Exemple         |
| --------- | --------------------------------------------------------------------- | --------------- |
| -e        | vérifie si l'argument passé existe dans le répertoire courant         | [ -e $fichier ] |
| -f        | vérifie si l'argument passé est un fichier dans le répertoire courant | [ -f $fichier ] |
| -d        | vérifie si un fichier est un répertoire                               | [ -d $fichier ] |

Et également des opérations sur les chaines de caractères :

| Opérateur | Description                                 | Exemple        |
| --------- | ------------------------------------------- | -------------- |
| =         | vérifie si deux chaines sont égales         | [ $s1 = $s2 ]  |
| !=        | vérifie si deux chaines sont différents     | [ $s1 != $s2 ] |
| -z        | vérifie si une chaine de caractère est vide | [ -z $chaine ] |

## Quelques commandes utiles

### echo

La commande `echo` permet d'afficher du code dans le terminale.
On peut l'utiliser par exemple lorsque l'on souhaite afficher la valeur d'une variable :

```bash
echo "Les chemins vers des exécutables sont : $PATH" # On fait bien attention à utiliser " et pas ' pour les chaines de caractères.
```

### grep

La commande grep est utilisée pour rechercher des motifs dans des fichiers ou des flux de données. Voici un exemple simple permettant de rechercher dans un fichier C la liste de tous les includes réalisés :

```bash
grep "#include" < fichier.c
```

### du

La commande `du` est utilisée pour afficher l'utilisation de l'espace disque par les fichiers et répertoires. Voici un exemple affichant la taille de chaque répertoire dans le répertoire courant de manière lisible pour un humain :

```bash
du -h
```

### wc

La commande `wc` permet de compter le nombre de caractères, le nombre de mots et le nombre de lignes du fichier passer en paramètres.
Par exemple, sur le fichier `.bashrc` on pourra écrire :

```bash
wc ~/.bashrc
```

On peut également combiner cette commande à d'autres.
Par exemple, si l'on veut savoir combien de fichier commence par la lettre `B` ou `b`, on pourra écrire :

```bash
ls | grep "^[Bb]" | wc -l
```
