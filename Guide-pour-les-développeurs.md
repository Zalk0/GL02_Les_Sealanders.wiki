## Introduction

Cette page est destinée aux développeurs qui auront à maintenir le code. Elle décrit l'organisation du programme et les pistes d'évolution à moyen terme de l'application.

## Organisation 
### Hiérarchie des fichiers
Cette application est organisée comme suit : 
![hiérarchie](https://github.com/Zalk0/GL02_Les_Sealanders/blob/main/arbo.svg)
- Le dossier **data** :
  - Contient toutes les données nécessaires à l'application.

- Le dossier **src** :
  - Le sous-dossier "fonctions" : Contient toutes les fonctionnalités de l'application.
  - "GiftParser.js" : Un parser.
  - Objet Quiz : Un objet Quiz.
  - "CaporalCli.js" : Élément central de l'application, à partir duquel toutes les fonctions se lancent.

- Le dossier **spec** :
  - Sert pour les différents tests de l'application.


### Logique du code
Pour ce qui est du fonctionnement du code en lui-même, comme dit précédemment, l'appel des fonctions se fait dans le fichier "CaporalCli.js", donc pour tout ajout de fonctionnalité cela devra passer par ce fichier en ajoutant une nouvelle commande. <br><br>Ensuite, lorsque la fonction est appelée, elle utilise un module qui est exporté du fichier JavaScript qui porte le même nom dans le dossier "fonctions". Ainsi, toutes les améliorations ou debug se feront directement dans le fichier du même nom.

## Pistes d'évolution à moyen terme

