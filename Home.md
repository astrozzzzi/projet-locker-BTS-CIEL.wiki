# **1. Présentation du projet**

Le Projet Locker consiste à concevoir et développer un système de consignes connectées permettant le dépôt et le retrait de colis de manière sécurisée et automatisée.
Ce système s’inspire des solutions utilisées par de grandes plateformes de livraison et permet :
le dépôt de colis par un livreur,
la récupération des colis par les clients,
la gestion logicielle complète (base de données, API, site web, application mobile),
le pilotage matériel des casiers (électro-aimants, Raspberry Pi, Arduino).
Le projet est réalisé dans le cadre du BTS Cybersécurité – Informatique et Réseaux.


## **2. Objectifs du projet**

* Mettre en place une architecture complète (logicielle et matérielle)
* Garantir la sécurité des données et le respect du RGPD
* Développer une API centralisée
* Assurer la communication entre les différents systèmes
* Travailler en équipe avec une organisation professionnelle (Git, tests, documentation)

## **3. Architecture globale**

 ### Le projet repose sur plusieurs briques :
*  Base de données MySQL
*  API (accès aux données pour tous les services)
*  Site web (clients)
*  Application mobile (livreurs)
*  Pilotage du locker (Raspberry Pi)
*  Serveur SMS (Arduino + shield SIM)

## **4. Organisation du dépôt GitHub**

Le dépôt GitHub est organisé en 5 répertoires principaux afin de faciliter le travail collaboratif et le suivi des contributions.
  Répertoire principal (commun)
 ### Ce répertoire contient tout ce qui est commun à l’ensemble des étudiants :
* Documentation globale du projet
* Cahier des charges
* Diagrammes (architecture, UML, SysML)
* Scripts communs
* Fichiers de configuration partagés
* Wiki et ressources générales
  Tous les étudiants utilisent et mettent à jour ce répertoire.

  Répertoires étudiants

 ### Il existe un répertoire par étudiant, chacun correspondant à un rôle précis dans le projet:

 1. etudiant-1-Anas
 2. etudiant-2-Tom
 3. etudiant-3-Elkarim
 4. etudiant-4-Alexandre

###  Chaque répertoire étudiant contient :

* le code développé par l’étudiant,
* la documentation spécifique à sa partie,
* les tests unitaires,
* les scripts d’installation ou de configuration.

  ### Cela permet :
* une meilleure lisibilité du projet,
* une traçabilité claire du travail de chacun,
* une évaluation facilitée.


## **5. Répartition des rôles (exemple)**

etudiant-1-Anas : Base de données, API, sécurité, RGPD, serveur SMS

etudiant-2-Tom : Programmation et instrumentation du locker

etudiant-3-Elkarim : Site web (clients, PDF, notifications, suivi colis)

etudiant-4-Alexandre : Application mobile (livreur, scan, communication)

## **7. Outils utilisés**

* Git & GitHub (gestion de versions)
* MySQL
* Raspberry Pi
* Arduino (shield SIM & Ethernet)
* Langages : HTML, CSS, JavaScript, PHP, C#, Python (selon les modules)
* Méthodologie de gestion de projet (Agile / Scrum ou Cycle en V)
* MagicDraw(creation de diagrame) 