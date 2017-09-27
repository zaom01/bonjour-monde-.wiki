# Table des matières
1. [Introduction](#introduction)
2. [Spécification des exigences](#exigences)

    ``1.`` [Fonctionnement général](#fonctionnement)

    ``2.`` [Administrateur du système](#admin)

    ``3.`` [Administrateur de projet](#projet)

    ``4.`` [Annotateur](#annotateur)

    ``5.`` [Lecteur](#lecteur)

    ``6.`` [Sécurité](#securite)

    ``6.1.`` [Connexion](#connexion)

    ``6.2.`` [L'accès au documents](#acces)

    ``7.`` [Interfaces externes](#interfaces)

3. [Glossaire](#glossaire)

4. [Contraintes d’ordre général](#contraintes)

5. [Évolution de l'application](#evolution)

<a name="introduction"></a>
# Introduction
L'application UQO-annotator permettra de modifier des fichiers .xmi avec annotations produites par l'outil [cTakes](http://ctakes.apache.org/) ([exemple](inputData.xml) d'un fichier produit par cTakes) ou annoter des fichiers texte. Dans son fonctionnement, UQO-annotator sera similaire à l'outil [brat](http://brat.nlplab.org/index.html). Ses fonctionnalités incluent création/suppression de catégories, création/suppression d'annotations, gestion d'annotateurs par projet.

Dans l’application, un projet n’est autre qu’un corpus de fichiers texte. Chaque projet possède ses propres catégories d’annotations. Une annotation peut être définie dans une ou plusieurs catégories.

L’application n’est pas réservée à un seul domaine d’application - elle sera utile dans multiples contextes où l’utilisation des annotations est nécessaire. En particulier, elle s’intègre bien dans un contexte de recherche et d’apprentissage à partir de textes écrits.
Par exemple, le département de pédiatrie d’un hôpital universitaire pourrait créer un corpus comportant les notes médicales de ses patients, puis les annoter selon les catégories “symptôme” et diverses maladies. Il serait ensuite possible, par exemple, pour un étudiant en pédiatrie de retrouver tous les symptômes associés au patients où l’annotation “diabète” apparaît dans son dossier.
Une utilisation future de l’application pourrait exploiter les bénéfices de l’apprentissage automatique afin de trouver des liens auparavant inconnus entre certains symptômes et maladies.

On suppose qu’un utilisateur type n’a pas nécessairement d’expertise particulière en informatique et le logiciel doit donc être assez intuitif.

<a name="exigences"></a>
# Spécification des exigences

<a name="fonctionnement"></a>
1. Fonctionnement général

    1.1 L’application doit être disponible 
          sur le web.

    1.2 L’application doit prendre en compte les différents problèmes d’accès concurrent.

    1.3 On distingue quatre types d’utilisateurs pour cette application.

| Utilisateurs  | Fonctions |
| ------------- | ------------- |
| Administrateur du système  | Il doit pouvoir gérer les administrateurs de projet  |
| Administrateur du projet  | Il doit pouvoir créer un projet, gérer les annotateurs du projet, gérer les catégories d’annotation, gérer les documents du projet  |
| Annotateur  | Il doit pouvoir consulter et annoter un document |
| Lecteur  | Il doit pouvoir consulter les documents annotés |
<p align="center">Table: Rôles des utilisateurs</p>


    1.4 L’application doit offrir la possibilité de consulter les statistiques sur les documents annotés.

<a name="admin"></a>
2. Administrateur du système

    2.1. Il doit pouvoir créer un compte d'administrateur de projet pour chaque projet.

    2.2. Il a aussi tous les droits d'administrateur de projet.

<a name="projet"></a>
3. Administrateur de projet

    3.1. Il doit pouvoir définir le corpus à annoter (téléverser ses documents).

    3.2  Les fichiers ajoutés au projet sont soit des fichiers texte .txt 
         soit des fichiers xml .xmi produits par l'outil cTakes.

    3.3. Il doit pouvoir définir les catégories du projet.

    3.4. Il doit pouvoir ajouter de nouveaux utilisateurs (annotateurs) de projet.

    3.5. Il a aussi tous les droits d'annotateur.

<a name="annotateur"></a>
4. Annotateur<br><br>
    <code width="200%">
    4.1. Il doit pouvoir sélectionner un fichier à annoter si ce fichier fait partie de son projet.<br><br><br><br><br><br>
    4.2. Il doit pouvoir visualiser les annotations existantes d'une catégorie donnée et les textes correspondants.<br>
    <br>
    4.3. Il doit pouvoir supprimer une annotation existante.<br><br>
    4.4. Il doit pouvoir ajouter une nouvelle annotation à partir d'un texte sélectionné.<br><br>
    4.5. Plusieurs annotations peuvent être associées au même texte.</code>
    


<a name="lecteur"></a>
5. Lecteur

    5.1 Il doit pouvoir visualiser les différentes annotations d’un corpus de texte et les catégories qui en découlent.

    5.2 Il a la possibilité de télécharger un fichier ou un corpus entier avec ses différentes annotations.

<a name="securite"></a>
6. Sécurité

<a name="connexion"></a>
    6.1. Connexion

        6.1.1. L’application doit permettre à un utilisateur de se connecter grâce à son compte d’utilisateur et un mot de passe.

        6.1.2. L’application doit permettre de restaurer le mot de passe en cas de perte.

<a name="acces"></a>
    6.2. L'accès au documents

        6.2.1. L’application doit permettre de gérer les accès et les restrictions aux projets et documents.

<a name="interfaces"></a>
7. Interfaces externes

    7.1. Interface d’authentification des utilisateurs

    Cette interface est la porte d’entrée du logiciel et sert à récupérer les informations de l’utilisateur en question.
    Source de données : Les données en relations avec les utilisateurs sont récupérées directement de la base de données en place.
    Relation avec les autres interfaces : Cette interface définit les droits que l’utilisateur a lorsque sa session est commencée.

    7.2. Interface de sélection du répertoire

    Cette interface permet la sélection du projet et du fichier qui sera ouvert. Elle permet aussi d’importer un nouveau fichier texte.
    Source et destination de données : Les données sont récupérées et importées directement de la base de données en place.
    Relation avec les autres interfaces : Cette interface définit ce qui sera ouvert dans l’interface de manipulation des données.

    7.3. Interface d’administrateur de projet

    Cette interface permet à l’administrateur d’ajouter des annotateurs à son corpus.
    Source et destination de données : Toutes données modifiées ou ajoutées (permissions et utilisateurs) proviennent de la base de données en place.
    Relation avec les autres interfaces : Cette interface en affecte plusieurs dont l’interface de manipulation des données.

    7.4. Interface de manipulation des données

    Cette interface permet de visualiser le fichier xml et de lui appliquer des annotations.
    Destination de données : Toutes données modifiées prennent effet directement dans la base de données en place.
    Relation avec les autres interfaces : Cette interface est dépendante de l’interface de création de catégories.

    7.5. Interface de création de catégories

    7.6. Interface de l’administrateur système

<a name="glossaire"></a>
# Glossaire
+ Administrateur de projet
> Un utilisateur créateur d’un projet. Celui-ci peut déterminer les catégories d’annotations associées au corpus, ajouter des annotateurs au projet, et importer des fichiers textes au corpus. Tous les privilèges accordés aux annotateurs sont étendus à l’administrateur.
+ Administrateur de système
> Celui-ci peut ajouter des administrateurs de projet et est responsable des considérations techniques du système (p. ex. régler les problèmes de connexion, etc.)
+ Annotateur
> Un utilisateur ayant les droits d’accès à un corpus et ajouter des annotations aux documents du corpus selon les catégories d’annotations appartenant au projet. Tous les privilèges accordés aux lecteurs sont étendus aux annotateurs.
+ Annotation
> L’association d’une partie d’un texte à une catégorie prédéfinie dans le corpus. Dans le contexte de la présente application, une annotation produit aussi un symbole visuel sur le texte en question, soit le surlignage du texte visé et une note indiquant la catégorie spécifiée.
+ Catégorie
> Une catégorie d’annotation déterminée par l’administrateur de projet. Ces catégories sont les seules annotations possibles pour l’annotateur.
+ Corpus
> L’ensemble des utilisateurs (administrateur, annotateurs), des catégories d’annotation et des textes qui sont associés au même au projet.
+ Lecteur
> Un utilisateur quelconque qui accède à la partie publique de l’application via le web.
+ Projet
> Collection des textes (documents UIMA), avec leurs annotations respectives, comprises dans un projet.
+ Texte de corpus
> Le fichier texte ou le fichier de format UIMA.

<a name="contraintes"></a>
# Contraintes d’ordre général
- Tout le cheminement (cahier de charges, plan de tests, code, ...) doit être partagé sur GitHub.

- L'application doit fonctionner au moins sur les navigateurs Chrome et Firefox.

- L'application sera développée en utilisant soit la plateforme de développement Firebase, soit Docker sur un VPS Linux, soit ... .

<a name="evolution"></a>
# Évolution de l'application

- Traitement des situations où deux annotateurs ne sont pas en accord (e.g. niveau de certitude).