# Rapport Projet OS 2 :

* Antoine Geonet
* Simon Maes
* Simon Moers
* Pauline Vanderhulst

#

## 1) Introduction

Le projet vise à simuler une saison d'un championnat de Formule 1. Il simule donc chaque week-end de course, allant des essais jusqu'aux grands prix. Il y un donc aussi un classement général au championnat qui sera mis à jours à chaque fin de week-end. 

Ce programme est écrit C et qui doit être exécuté sous un environnement unix.  

## 2) Analyse du travail
  * Schéma du fonctionnement du projet  

<img width="1744" alt="OS projet 2 (1)" src="https://user-images.githubusercontent.com/94972132/212486065-3a25c929-141c-404f-8f21-0da76abab728.png">

  * Schéma du squelette du projet

```c
Projet 0S 2 {
    lib {
        Car.h
        Championship.h
        Race.h
        RaceUtils.h
        Displayer.h
        TimedRace.h
        NumberUtils.h
        Random.h
        SHMUtils.h
        Stockage.h
        StrUtil.h
    }
    main.c
    calendar
    ranking
    sos
}
```

*  ### *Executables:*
 **_Main.c_**  
Le « main.c » a comme but le bon démarrage du programme. Celui-ci commence par nettoyer la mémoire partagée avec la fonction clearSHM(), enregistrer le PID principal avec registerMainPid(getpid()), créer un tableau de voitures avec Car cars[] et vérifie s'il y a un fichier de stockage de points existant ou non avec access(FILE_POINT, F_OK) == 0 pour charger ou stocker les points de chaque voiture. Ensuite, il lit le type de week-end de course avec getWeType(weType).

Il y a ensuite une condition vérifiant si le type de week-end est "classic" ou "special" et agit en conséquence, avec des essais libres, les qualifications et la course finale pour le week-end classique,... Il y a un pointage pour chaque course et le stockage des points est effectué à la fin. Il y a une sortie du programme avec "Plus de week-end" si le type de week-end n'est pas reconnu ou que les week-ends défini sont fini.

*  ### *Utilitaires - lib:*
 **_Car.h_**  
Cet utilitaire contient une structure de données "Car" qui représente une voiture dans la simulation de course, elle contient les informations de la voiture comme l'ID, le PID, l'adresse de mémoire partagée, les points, les temps... Cet librairie a aussi des fonctions pour créer une voiture de base, obtenir le temps actuel d'un tour, simuler un tour pour une voiture, afficher les informations d'une voiture, vérifier si une voiture va aux stands, trier les voitures par temps de tour, et des fonctions de comparaison. Des constantes sont présentes pour les temps minimaux et maximaux, le temps passé aux stands, etc. Ces différentes fonctions sont utilisées pour simuler les courses et gérer les informations des voitures.

 **_Championship.h_**
Cette librairie contient des fonctions pour gérer un championnat. La fonction deleteFirstLine() supprime la première ligne du fichier et getWeType() renvoie le type de week-end ('classic' ou 'special') qui se trouve sur la première ligne du fichier. La fonction getSize() renvoie la taille du fichier.

 **_RaceUtils.h_**  
La librairie RaceUtils contient des fonctions relatives à la course de voitures. Il y a une structure de données "Course" qui contient des informations sur les meilleurs temps de chaque tour et de chaque voiture ayant réalisé ces temps. Il y a des fonctions pour initialiser une course, commencer une course, afficher les données de la course dans une fenêtre, et convertir les données de la course en chaîne de caractères pour l'affichage.

 **_Displayer.h_**  
Cette librairie contient des fonctions pour l'affichage d'une interface utilisateur en mode console. display_init() initialise l'interface en désactivant l'affichage du curseur et en créant une fenêtre qui remplit tout l'écran. Les fonctions display_titles() et display_data() permettent d'afficher les titres de colonnes et les données des voitures. Ces fonctions utilisent la librairie ncurses pour gérer l'affichage dans la console.

 **_TimedRace.h_**  
La librairie TimedRace est utilisée pour lancer une séance d'essais libres de course de voitures. Elle prend en entrée un tableau de voitures, leur nombre, un booléen pour indiquer s'il y a un bonus de temps pour certaines voitures, et une chaîne de caractères pour indiquer le type de course. Elle utilise les processus pour simuler les tours des voitures et affiche les temps de chaque voiture sur l'écran à chaque tour. Elle met également à jour les meilleurs temps pour chaque secteur de la course et affiche ces informations sur l'écran. Elle se termine en arrêtant l'affichage et en fermant tout les processus en cours d'exécution.

 **_Race.h_**  
Ce fichier simule une course de voitures de type sprint. Comme pour les essais libres, Il utilise des processus enfants pour simuler les différents tours de chaque voiture, et utilise une mémoire partagée pour stocker les informations sur les voitures et l'état de la course. Il utilise également la bibliothèque ncurses pour afficher les informations sur les voitures et la course à l'écran. La fonction comporte une boucle qui s'exécute tant qu'il y a des voitures qui n'ont pas fini la course. Chaque processus enfant simule un tour de la voiture associée, et met à jour les informations sur la voiture dans la mémoire partagée. Lorsque toutes les voitures ont fini la course, le programme affiche les résultats finaux et se termine.

 **_NumberUtils.h_**  
Celui-ci Aide à la concaténation d'un nombre avec une string et gère toutes les fonctionnalités utiles des type "integer".

 **_Random.h_**  
Random.h est un fichier utilitaire qui contribue à générer un nombre aléatoire pour les temps de secteurs et le meilleur tour. Grace à la seed on évite que 2 nombres généré en même temps soient les mêmes.

 **_SHMUtils.h_**  
Cette librairie contient des fonctions liées à la mémoire partagée (SHM) et à la création de processus enfants. La fonction createPid() permet de créer des processus enfants et de les associer à chaque voiture de la course. La fonction clearSHM() permet de détacher tous les segments de la mémoire partagée. Tandis que la fonction registerMainPid() permet d'enregistrer le PID principale dans la mémoire partagée. getMainPid() permet de récupérer le PID principale stocké dans la mémoire partagée et setCourseState() permet de définir l'état de la course (en cours ou finie). Il y est aussi présent une fonction getCourseState() qui permet de récupérer l'état de la course. Les fonctions insertCarArray() et getCarArray() permettent d'insérer et de récupérer les informations sur les voitures de la course dans la mémoire partagée. La fonction updateCarInSM() permet de mettre à jour les informations sur une voiture dans la mémoire partagée.

 **_Stockage.h_**  
Stockage.h possède deux fonctions: save() qui lui sauve l'array de voiture dans le fichier FILE_NAME et la fonction load() récupère les numéros de voiture dans le fichier et insère les voitures dans l'array en paramètre.

 **_StrUtils.h_**  
L'utilitaire StrUtils.h permet tout d'abord de convertir un temps en format string "xh ym zs" (timeToStr()) et le stocke dans un buffer. Ensuite il renvoie la taille que le buffer doit avoir pour utiliser la méthode

*  ### *Utilitaires - fichiers:*
 **calendar**  
Defini les différents week-end d'un championnat.

 **ranking**  
Stocke le classement des différentes voitures et leurs points pour un championnat.

 **sos**  
Fichier shell qui reset l'affichage du terminal pour éviter des bugs

## 3) Choix effectués :

Le premier choix à faire était de savoir ce que nous allions mettre dans la mémoire partagée :
- Le PID du processus principal (*ou MainPID*), afin de savoir à tout moment si le processus courant est le principal
ou pas. 
- La liste de toutes les structures voiture, afin d'avoir à tout moment les infos sur les voitures.
- L'état de la source (pour les courses dans le temps), afin que le processus qui s'occupe du temps de la course
puisse prévenir les autres de l'état de la course.
- Le nombre de voitures qui ont fini (pour les courses avec des tours) afin de savoir combien de voiture ont terminé
la course et quand il faut donc l'arrêter.

Pour stocker les points des voitures entre les week-ends, nous avons décidé de stocker ces informations dans un fichier
afin de pouvoir reprendre un championnat à tout moment

Un championnat se paramètre via un fichier externe aussi. Il faut définir les week-ends dans ce fichier ligne par
ligne (*classic ou special*). Et lancer le programme à chaque week-end. Cela permet de modifier un championnat en cours
assez facilement.

## 4) Conclusion
*  ### *Conclusion:*
En conclusion, ce projet a présenté certaines difficultés, mais grâce à une bonne planification et un travail en équipe, nous avons finalement été en mesure de proposer une code fonctionnel qui répond à la grande majorité des consignes données. Nous avons appris beaucoup au cours de ce projet, celui-ci nous a permis d'approfondir nos connaissances et les fonctionnalités avancées que peut nous apporte ce langage.

*  ### *Difficultés rencontrées:*
   * Antoine: J'ai eu quelques soucis à comprendre le fonctionnement de la mémoire partagée
   * Simon Maes: L'inclusion croisée, le fait que plusieurs fichier *.h* dépendent chacun d'entre eux. C'était une difficulté qui m'a pris pas mal de temps avant de la corriger (surtout à se rendre compte de sa présence). 
   * Simon Moers: Fonctionnement de la mémoire partagée.
   * Pauline : J'ai eu quelques problèmes à certains moments, de comprendre quelques parties du code. La mémoire partagée m'a paru aussi compliquée

*  ### *Améliorations possibles:*
   * Implémentation du nom des différents pilotes et circuits
   * Gestion avec sémaphore
   * Nombre des tours et temps en fonction de la distance des différents cricuits

## 5) Conclusion personnelle
  * Antoine: C'est donc la deuxième fois que je repasse ce projet. J'ai une meilleure compréhension dans le langage de programmation c. Le sujet m'intéresse énormément étant un spectateur friand de forumle 1. Notre groupe était vraiment agréable et même si effectivement on pas tous le même niveau, on essaie au moins de comprendre le fonctionnement du programme. J'ai personnellement pris plus de plaisir que l'année passée car j'ai moins de lacunes en c.
  * Simon Maes: Le projet était un véritable challenge et m'a permis de mieux me familiariser avec le c et même avec la programmation en général. Il y avait une bonne entente dans le groupe ce qui a permis le projet beaucoup chouette à travailler.
  * Simon Moers: La complexité du projet par rapport au projet de l'an passé est bien plus élevée mais le résultat finale est plus ambitieux et satisfaisant. Ce projet m'a obligé a approfondir mes compétences et ma compréhension. En ce qui concerne le travail de groupe, comme dans tout groupe, nos compétences en C varient mais tous les membres du groupe se sont montrés très impliqués et motivés pour atteindre nos objectifs communs.
  * Pauline: J'ai trouvé ce projet plus intéressant que celui de première. Je comprend mieux le langage que l'année passée même si j'ai beaucoup de lacunes en C comparé aux autres membres du groupe. J'ai trouvé qu'il y avait une bonne cohésion de groupe, tout le monde était la à chaque cours et on s'appelait souvent.


## Rapports réunion

* ### *Lundi 24 septembre :*
  * Implémentation fonction random pour générer les temps
  * Division de l'intitulé en fonction à dispatcher dans des fichier *.h*
  * Réunion discord

* ### *Lundi 03 octobre :*
  * Implémentation d'une structure Car
  * Fonction qui fait tourner la voiture pour un seul et unique tour 
  * Implémentation des meilleurs tours Bests S1/S2/S3 et du meilleur temps en un tour

* ### *Lundi 10 octobre :*
  * Génération d'une voiture de base
  * Mise à jour de la fonction MakeCarTurn pour permettre à Celle-ci de faire tourner plusieurs voitures
  * Chaque voiture à maintenant son Best S1/S2/S3 et meilleur temps

* ### *Mercredi 19 octobre :*
  * Implémentation de la mémoire partagé
  * Fonction qui fait office de chrono pour une course
  * Processus parent qui lance (avec fork) des processus enfants représentant chaque voiture
  * Réunion discord 

* ### *Lundi 31 octobre :*
  * Réunion discord 
  * Update du rapport
  * Recherche pour la mémoire partagée

* ### *Dimanche 6 novembre :*
  * Réunion discord
  * avis sur le wiki
  * gestion de la mémoire partagée

* ### *Lundi 7 novembre :*
  * Discussion et réflexion
  * Possibilité de parcourir le moins possible le tableau en mémoire partagé (trop lourd)
  * Pouvoir lire le tableau en mémoire partagée. Le copier en local pour ensuite trier et afficher celui-ci
  * Ajout d'un 22eme processus qui gère le temps
  * gestion de la mémoire partagée

* ### *Lundi 21 novembre :*
  * Stockage des données
  * Spécifications sur le rapport et le rendu du projet finale

* ### *Lundi 28 novembre :*
  * Mise en place d'une idée pour l'affichage

* ### *Samedi 03 décembre:*
  * Ajout des différentes fonctions afin de gérer les temps par tour, ...

* ### *Mardi 06 décembre:*
  * Idée pour les sémaphores (si possible) et suggestion algorithme

* ### *Lundi 12 décembre:*
  * Implémentation d'un fichier championnat (gérer la suite de week-end)

* ### *Lundi 12 décembre:*
  * Implémentation d'un fichier championnat (gérer la suite de week-end)

* ### *Lundi 19 décembre:*
  * Les sémaphore pour le projet (pratique)

* ### *Vendredi 6 janvier:*
  * Premier affichage d'une course avec un X nombre de tours
  * "ncurses"


* ### *Mardi 10 janvier:*
  * Recherche pour l'affichage des points a la fin d'un championnat (non fonctionnel)


* ### *Vendredi 13 janvier:*
  * Réglage finale de l'afficheur et des différents week-end
  * début du classement championnat

* ### *Samedi 14 janvier:*
  * Stockage des points fonctionnel
  * Affichage classement championnat
  * Finalisation projet


    

    

***
