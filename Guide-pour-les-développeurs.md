## Introduction

Cette page est destinée aux développeurs qui auront à maintenir le code. Elle décrit l'organisation du programme et les pistes d'évolution à moyen termes de l'application.

## Orgnanisation 
### Hiérarchie des fichiers
Cette application est organisé comme suit : 
![hiérarchie](https://github.com/Zalk0/GL02_Les_Sealanders/blob/main/arbo.svg)
L'application tourne autour de 3 dossiers principaux :
- Le dossier __**data**__ qui contient toutes les données nécessaires à l'application.<br>
- Le dossier __**src**__ qui contient d'une part le sous-dossier "fonctions" qui contient toutes les fonctionnalités de l'application, mais aussi un parser (GiftParser.js), un objet Quiz et "CaporalCli.js" qui est l'élément central de l'application car toutes les fonctions se lancent de ce fichier.<br>
- Finalement le dossier __**spec**__ qui sert pour les différents tests de l'application.

### Logique du code
Pour ce qui est du fonctionnement du code en lui-même, comme dit précédemment, l'appel des fonctions se fait dans le fichier "CaporalCli.js", donc pour tout ajout de fonctionnalité cela devra passer par ce fichier en ajoutant une commande possible. <br><br>Ensuite lorsque la fonction est appelé elle utilise un module qui est exporté du fichier javascript qui porte le même nom dans "fonctions" donc toutes améliorations ou débug ce fera directement dans le fichier de même nom.

