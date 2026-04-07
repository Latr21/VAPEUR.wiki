# 1. Imaginer et décrire l'application
## Imaginer
Le projet prendra la forme d'une plateforme e-commerce de jeu vidéo (Inspiration **Steam**)
L'objectif est de proposer une application par laquelle un utilisateur pourra parcourir une librairie de jeux dématérialisés.

## Décrire
Il pourra notamment :
- Parcourir différentes listes de jeux du magasin avec la liberté de:
	- d'appliquer des filtres pour personnaliser sa boutique
	- visualiser une liste de découverte basée sur les jeux possédés
- Accéder aux détail de la fiche d'un jeu, laquelle proposera les informations suivantes :
	- le titre du jeu
	- une courte description
	- le prix du titre
	- la date de publication du jeu sur la plateforme
	- la liste des avis des autres utilisateurs
- Accéder à son espace de profil, lequel proposera les informations suivantes:
	- le pseudo de l'utilisateur
	- le tag (#) de l'utilisateur
	- la biographie de l'utilisateur
	- la liste des titres mis en avant pas l'utilisateur
	- la liste des titres les plus joués par l'utilisateur
	- la liste des succès liés aux jeux possédés par l'utilisateur
- Accéder à sa bibliothèque personnelle, laquelle proposera les informations suivantes:
	- La liste des titres possédés par l'utilisateur
	- Les titres actuellement installés sur la machine de l'utilisateur
	- Les titre en commun avec les contacts de l'utilisateur
- Accéder à une liste de contacts pour simplifier l'aspect communautaire de la plateforme

La plateforme doit simplifier la diffusion et la gestion des titre vidéo ludiques en proposant une dématérialisation centralisée ainsi que favoriser les échanges communautaires autour des sorties des studios de développement. 

---
## Fonctionnalités principales

### Magasin

- Parcourir le catalogue de jeux
- Liste des découvertes basée sur les jeux possédés
- Liste de souhaits
- Boutique de points
- Actualités et classements
- Afficher le détail d’un jeu :
   - Titre
   - Courte description
   - Prix
   - Date de publication
   - Avis des autres utilisateurs
- Acheter un jeu
- Vérification de l’âge selon les catégories

### Bibliothèque personnelle

- Liste des titres possédés
- Titres actuellement installés sur la machine
- Titres en commun avec les contacts
- Accès aux succès déverrouillés et déverrouillables
- Gestion de l’inventaire

### Profil utilisateur

- Pseudo et tag (#) de l’utilisateur
- Biographie
- Liste des titres mis en avant
- Liste des titres les plus joués
- Liste des succès liés aux jeux possédés
- Accès à la liste de contacts

### Communauté

- Participer aux discussions
- Accéder au Workshop et au Marché
- Visionner des diffusions
- Rejoindre des groupes et communautés

---

## Menus principaux

| Menu       | Actions                                                                                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Magasin    | Parcourir le catalogue, Liste des découvertes, Liste de souhaits, Boutique de points, Actualités, Classements, Afficher le détail d’un jeu, Acheter un jeu |
| Communauté | Discussions, Workshop, Marché, Diffusions                                                                                                                  |
| Profil     | Activité, Profil, Contacts, Jeux, Groupes, Contenus, Badges, Inventaire, Rétrospective                                                                     |

---

## Fonctionnalités détaillées

- Afficher le catalogue complet des jeux
- Filtrer par catégorie(s)
- Accéder au panier
- Accéder à la liste de souhaits
- Accéder à la page de profil
- Accéder à la liste de contacts
- Vérification de l’âge selon les catégories de jeu
- Liste des communautés par jeu
- Rédaction et consultation des avis pour les jeux
- Accès à sa bibliothèque personnelle
- Suivi des succès déverrouillés et déverrouillables
- Gestion et consultation de l’inventaire

---

## Technologies et outils

- Frontend : React / React Native
- Backend : Node.js + Express
- Base de données : PostgreSQL / MongoDB
- Diagrammes et schémas : PlantUML, Figma
- Gestion de versions : Git + GitHub
- Sécurité : HTTPS, OAuth2, JWT
- Méthodologie : Agile Scrum avec sprints de 2 semaines

---