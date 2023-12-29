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

1. **Nouvelles fonctionnalités CLI :** ajouter de nouvelles commandes CLI dans le fichier "CaporalCli.js" pour créer de nouvelles fonctionnalités à l'application. Ces commandes pourraient inclure des améliorations, des options de personnalisation ou des fonctionnalités spécifiques demandées par le client.

2. **Amélioration de la doc :** enrichir la documentation du code, en particulier au niveau des fichiers du dossier "fonctions". Ajouter des commentaires explicites, des exemples d'utilisation et des descriptions détaillées pour faciliter la compréhension du code par de futurs développeurs.

3. **Gestion des erreurs :** renforcer la gestion des erreurs dans le code, via l'affichage de messages d'erreur clairs et intuitifs en cas de problèmes.

4. **Optimisation des performances :** évaluer et optimiser les performances du script de Parse. Cela permettrait une optimisation globale des requêtes de recherche et d'ajout.

5. **Intégration d'une interface graphique :** envisager le développement d'une interface graphique. Cela permettrait un plus grand déploiement et une meilleure utilisation au près de personnes plus distantes de l'informatique. Des technologies comme Electron pourraient être utilisées, tout en réfléchissant à une Direction Artistique au projet (Mockup, etc...).