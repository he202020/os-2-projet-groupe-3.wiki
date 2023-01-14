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
  * plan de l’application (fichiers classe et lancement), découpage en modules (.c .h et spécifications), plan des modules principaux, …. réflection des différents éléments
  * Schéma du fonctionnement du projet
https://www.figma.com/file/xp5POuxH2QAOZaRyi4AfAC/OS-projet-2?node-id=0%3A1
  * Schéma du squelette du projet

*  ### *Executables:*
 **_Main.c_**  
Le « main.c » a comme but le bon démarrage du programme. Celui-ci commence par nettoyer la mémoire partagée avec la fonction clearSHM(), enregistrer le PID principal avec registerMainPid(getpid()), créer un tableau de voitures avec Car cars[] et vérifie s'il y a un fichier de stockage de points existant ou non avec access(FILE_POINT, F_OK) == 0 pour charger ou stocker les points de chaque voiture. Ensuite, il lit le type de week-end de course avec getWeType(weType).

Il y a ensuite une condition vérifiant si le type de week-end est "classic" ou "special" et agit en conséquence, avec des essais libres, les qualifications et la course finale pour le week-end classique,... Il y a un pointage pour chaque course et le stockage des points est effectué à la fin. Il y a une sortie du programme avec "Plus de week-end" si le type de week-end n'est pas reconnu ou que les week-ends défini sont fini.

*  ### *Utilitaires - lib:*
 **_Car.h_**  
Cet utilitaire contient une structure de données "Car" qui représente une voiture dans la simulation de course, elle contient les informations de la voiture comme l'ID, le PID, l'adresse de mémoire partagée, les points, les temps... Cet librairie a aussi des fonctions pour créer une voiture de base, obtenir le temps actuel d'un tour, simuler un tour pour une voiture, afficher les informations d'une voiture, vérifier si une voiture va aux stands, trier les voitures par temps de tour, et des fonctions de comparaison. Des constantes sont présentes pour les temps minimaux et maximaux, le temps passé aux stands, etc. Ces différentes fonctions sont utilisées pour simuler les courses et gérer les informations des voitures.

 **_Championnat.h_**
Cette librairie contient des fonctions pour gérer un championnat. La fonction deleteFirstLine() supprime la première ligne du fichier et getWeType() renvoie le type de week-end ('classic' ou 'special') qui se trouve sur la première ligne du fichier. La fonction getSize() renvoie la taille du fichier.

 **_Course.h_**  
La librairie contient des fonctions relatives à la course de voitures. Il y a une structure de données "Course" qui contient des informations sur les meilleurs temps de chaque tour et de chaque voiture ayant réalisé ces temps. Il y a des fonctions pour initialiser une course, commencer une course, afficher les données de la course dans une fenêtre, et convertir les données de la course en chaîne de caractères pour l'affichage.

 **_Displayer.h_**  
Cette librairie contient des fonctions pour l'affichage d'une interface utilisateur en mode console. display_init() initialise l'interface en désactivant l'affichage du curseur et en créant une fenêtre qui remplit tout l'écran. Les fonctions display_titles() et display_data() permettent d'afficher les titres de colonnes et les données des voitures. Ces fonctions utilisent la librairie ncurses pour gérer l'affichage dans la console.

 **_EssaisLibre.h_**  

 **_NumberUtils.h_**  
Aide à la concaténation d'un nombre avec une string, la fonction snprintf() dans le fichier strUtils.h demande la taille totale, grâce à ces 2 fonctions on peut calculer la taille des nombres

 **_Random.h_**  
Random.h est un fichier utilitaire qui contribue à générer un nombre aléatoire pour les temps de secteurs et le meilleur tour. Grace à la seed on évite que 2 nombres généré en même temps soient les mêmes.

 **_SHMUtils.h_**  
L'utilité de SHMUtils est principalement utiliser pour gérer les différents processus pid. Plusieurs fonction de ce fichier nous serons utiles par la suite tel que createPid  qui va créer tous les processus enfants et en associer un à chaque voiture, clearSHM qui va permettre après avoir attacher un processus dans la mémoire partagée de détacher tous les segments de la SM au processus utilisant cette fonction. L'implémentation des fonctions registerMainPid qui enregistre le pid principale dans la mémoire partagée et getMainPid qui renvoie le pid stocké dans la mémoire partagé sont aussi pris en compte.  Le fait de définir et connaitre le status et l'état de la course en cours est aussi conçu.

 **_Stockage.h_**  

 **_StrUtils.h_**  
L'utilitaire StrUtils.h permet tout d'abord de convertir un temps en format string "xh ym zs" et le stocke dans un buffer. Ensuite il renvoie la taille que le buffer doit avoir pour utiliser la méthode

*  ### *Utilitaires - fichiers:*
 **chamio**  

 **points**  

 **sos**  

## 3) Analyse -> tournée programmation, problème (concurrence), solution+justification des choix mémoire partagée (solution best S1 S2 et S3, différentes possibilités) et organisation au niveau du programme (Schéma "simplifié"). Choix d'algorithme sémaphore + justifier.
[*texte à remplacer*]

## 4) Conclusion
*  ### *Conclusion:*
En conclusion, ce projet a présenté certaines difficultés, mais grâce à une bonne planification et un travail en équipe, nous avons finalement été en mesure de proposer une code fonctionnel qui répond à la grande majorité des consignes données. Nous avons appris beaucoup au cours de ce projet, celui-ci nous a permis d'approfondir nos connaissances et les fonctionnalités avancées que peut nous apporte ce langage.

*  ### *Difficultés rencontrées:*
   * Antoine: J'ai eu quelques soucis à comprendre le fonctionnement de la mémoire partagée
   * Simon Maes: L'inclusion croisée, le fait que plusieurs fichier *.h* dépendent chacun d'entre eux. C'était une difficulté qui m'a pris pas mal de temps avant de la corriger (surtout à se rendre compte de sa présence). 
   * Simon Moers: Fonctionnement de la mémoire partagée.

*  ### *Améliorations possibles:*
   * Implémentation du nom des différents pilotes et circuits
   * Gestion avec sémaphore
   * Nombre des tours et temps en fonction de la distance des différents cricuits

## 5) Conclusion personnelle
  * Antoine:
  * Simon Maes:
  * Simon Moers: "La complexité du projet par rapport au projet de l'an passé est bien plus élevée mais le résultat finale est plus ambitieux et honorable. Ce projet m'a obligé a approfondir mes compétences et ma compréhension. En ce qui concerne le travail de groupe, comme dans tout groupe, nos compétences en C varient mais tous les membres du groupe se sont montrés très impliqués et motivés pour atteindre nos objectifs communs.
  * Pauline: 


## Rapports réunions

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


    

    
