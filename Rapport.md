# Rapport Projet OS 2 :

* Antoine Geonet
* Simon Maes
* Simon Moers
* Pauline Vanderhulst

#

## 1) Introduction :

A l'occasion du cours de Systèmes d'exploitations, nous avons eu la chance créer un logiciel écrit en langage de programmation C et qui doit être exécuté sous Linux.  
Le programme aura pour but de confectionner une simulation dynamique et interactive d'une course de Formule 1.  
Celui-ci doit être capable de gérer les qualifications, les temps de course, les temps intermédiaires ainsi que les temps finaux et le classement des pilotes en fonction des différents formats de week-end.



## 2) Analyse du travail: 
  * plan de l’application (fichiers classe et lancement), découpage en modules (.c .h et spécifications), plan des modules principaux, ….
  * Schéma du fonctionnement du projet
  * Schéma du squelette du projet

*  ### *Executables:*
 **Main.c**  

Le « main.c » a comme but le bon démarrage du programme. Celui-ci enregistre tout d'abord le pid principale et crée le pid de chaques voitures.
Par la suite, défini le status de la course en True.

*  ### *Utilitaires:*
 **_Car.h_**

 **_Course.h_**  

 **_NumberUtils.h_**  

 **_Random.h_**  

 **_SHMUtils.h_**  

 **_StrUtils.h_**  



## 3) Rapports réunions :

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

## 4) Difficultés: 
[*texte à remplacer*]

## 5) Amélioration possible: 
[*texte à remplacer*]

## 6) Conclusion :

[*texte à remplacer*]
    

    
