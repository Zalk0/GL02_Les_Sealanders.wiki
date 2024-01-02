# Introduction

Cette page est adressée à tous les utilisateurs pour les aider à se familiariser avec le logiciel.  
Elle contient des informations sur son utilisation et les fonctionnalités existantes.  
Le logiciel permet de manipuler des fichiers au format GIFT afin de réaliser des tests en ligne sur la plateforme Moodle.

# Utilisation

Le logiciel nécessite d'être connecté pour utiliser les commandes, les identifiants par défaut sont :  
id : prof  
mot de passe : profpass

## Démarrage rapide

Vous pouvez utiliser la commande suivante afin d'afficher l'aide du logiciel, la liste des commandes sera affichée.

`node . help`

Il vous suffira ensuite de suivre la syntaxe suivante afin d'exécuter des commandes :

`node . <nom de la commande> <arg1> <arg2> ...`

## Les fonctionnalités

Il y a actuellement 10 commandes dans l'application :
* Pour vérifier si un fichier GIFT est valide : `node . check <fichier>`
* Pour créer un fichier GIFT (bien indiquer .gift à la fin du nom) : `node . create <nom du fichier>`
* Pour ajouter une catégorie : `node . setCategory <fichier> <catégorie>`
* Pour ajouter un commentaire : `node . addComment <fichier> <commentaire>`
* Pour chercher une question : `node . searchQuestion <fichier> <question>`
* Pour créer un fichier VCard (uniquement prof) : `node . Vcard`
* Pour ajouter une question : `node . addQuestion <dossier> <fichier> <titre de la question>`
* Pour visualiser une question et ses réponses : `node . visualise <fichier> <titre exact de la question>`
* Pour afficher le profil d'un fichier d'examen en générant un histogramme (svg) des types de questions (alias : chart) : `node . profileChart <fichier>`
* Pour comparer le profil d'un examen avec un ou plusieurs fichiers de la banque nationale de questions (alias : compare) : `node . compareTestProfiles <examen> <dossier>`

# Roadmap

## Spécifications fonctionnelles SPEC

- [x] **SPEC1** : Composer un test au format GIFT (MUST)
- [x] **SPEC2** : Rechercher et visualiser des questions (MUST)
- [x] **SPEC3** : Sélectionner une question (MUST)
- [x] **SPEC4** : Vérifier la qualité du test (MUST)
- [x] **SPEC5** : Générer des fichiers VCard (SHOULD)
- [ ] **SPEC6** : Simuler la passation d'un test (COULD)
- [x] **SPEC7** : Afficher le profil d'un test GIFT ou d'une banque de questions (SHOULD)
- [x] **SPEC8** : Comparer le profil d'un test avec un ou plusieurs fichiers de la banque nationale de questions (SHOULD)
- [ ] **MAINTENANCE** : Le code sera maintenu et corriger au besoin. N'hésitez pas à nous contacter [Contact](#contact)
