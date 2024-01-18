# Shell

Le rôle du shell

## Interface utilisateur

### Différents types d'interpréteur

Il existe différents interpréteurs shell.
Par défaut, les systèmes basés sur Linux et Unix utilisent `bash`, mais il en existe bien d'autres.

| Nom | Description |
| --- | --- |
| sh | conforme au normes POSIX (donc portable) |
| bash | surcouche de sh (configurable par exemple) |
| zsh | shell du domaine public |

Par la suite nous verrons comment exécuter et écrire des scripts et commandes en ``bash``.

### Interpréteur Bash

L'interpréteur bash permet d'écrire du code shell afin de lancer des commandes dans le terminal.
Il est possible de le configurer afin de changer par exemple le prompt :
```bash
export PS1="\[\e[31m\][\[\e[m\]\[\e[38;5;172m\]\u\[\e[m\]@\[\e[38;5;153m\]\h\[\e[m\] \[\e[38;5;214m\]\W\[\e[m\]\[\e[31m\]]\[\e[m\]\\$ "
```
Le fichier `.bashrc` situé dans le répertoire ``~/`` permet de configurer l'interpréteur bash.
Dans ce fichier on retrouve des variables d'environnements, des alias et des  

## Combinaison de commande avec les ``pipes``

## Variables et 

### Variables variables d'environnements

Les variables d'environnements sont des variables spéciales permettant de 
Elles sont accessibles via la commande ``env``.

## Scripts bash

### Paramètres

### 

## Quelques commandes utiles

### echo

### alias et unalias

### grep
