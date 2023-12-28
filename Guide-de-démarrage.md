Bienvenue sur le wiki de GL02_Les_Sealanders !

# Utilisation

## Gift Parser CLI 
Le Gift Parser CLI est une interface en ligne de commande (CLI) développée en Node.js qui facilite la manipulation de fichiers au format GIFT (General Import Format Technology).

Il propose plusieurs **commandes** pour travailler avec des fichiers GIFT :
* Pour créer un quizz : `node caporalCLI.js create <chemin du fichier GIFT à créer>`
* Pour ajouter une catégorie : `node caporalCLI.js setCategory <chemin du fichier GIFT> "categorie"`
* Pour ajouter un commentaire : `node caporalCLI.js addComment <chemin du fichier GIFT> "Commentaire a ajouter"`
* Pour ajouter une question : `node caporalCLI.js addQuestion d../data/SujetB_data test.gift "chaine de caractère"`
* Pour rechercher une question : `node caporalCLI.js searchQuestion ../data/SujetB_data/ "chaine de caractère"` 
* Pour visualiser une question et ses réponses : `node caporalCLI.js visualise ../data/ "titre exact"`
* Pour afficher un fichier Vcard : `node caporalCLI.js Vcard`
    * Connection possible que pour le rôle de professeur
* Pour comparer le profil d'un test avec un ou plusieurs fichiers de la banque nationale de questions : `node caporalCli.js compare <test> <directory>`
* Pour afficher le profil d'un test ou d'une banque de questions en générant un histogramme (svg) des types de questions : `node caporalCli.js profileChart <chemin du fichier GIFT>`


# Roadmap

## Spécifications fonctionnelles SPEC

- [x] **SPEC1** : Composer un test au format GFIT (MUST)
- [x] **SPEC2** : Rechercher et visualiser des questions (MUST)
- [x] **SPEC3** : Sélectionner une question (MUST)
- [x] **SPEC4** : Vérifier la qualité du test (MUST)
- [x] **SPEC5** : Générer des fichiers VCard (SHOULD)
- [ ] **SPEC6** : Simuler la passation d'un test (COULD)
- [x] **SPEC7** : Afficher le profil d'un test GIFT ou d'une banque de questions (SHOULD)
- [x] **SPEC8** : Comparer le profil d'un test avec un ou plusieurs fichiers de la banque nationale de questions (SHOULD)
- [ ] **MAINTENANCE** : Le code sera maintenu et corriger au besoin. N'hésitez pas à nous contacter [Contact](#contact)
