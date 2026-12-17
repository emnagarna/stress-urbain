---
title: Suivi du projet
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Suivi de projet

<!--
> :bulb: Cette page documente l’évolution du projet dans le temps.
> Elle sert à rendre visibles les décisions, ajustements et apprentissages.
> Les entrées peuvent être hebdomadaires ou bi-hebdomadaires.  
> N'oubliez pas d’effacer ou de mettre en commentaires les notes (`>`) avant la remise finale.
-->

---

## Semaine 1 (4 - 10 septembre)

### Objectifs de la période
<!--- Clarifier la problématique
- Explorer les solutions existantes
- Produire un premier prototype conceptuel
-->

- Explorer des idées de représentation visuelle du stress sur une carte, pour un premier meeting avec le superviseur
- Rechercher des projets similaires existants
- Définir une première version des catégories de stress et du flux de signalement
- Esquisser l'architecture technique et l'interface

### Travail réalisé

!!! abstract "Avancement"
    - [x] Idées de représentation du stress sur la carte
        - agrégation par zone ou quartier,
          segments de rue plutôt que points isolés
    - [x] Idées de visualisation pour le dashboard urbaniste
        - Filtres, slider temporel, classement des zones les
          plus problématiques, comparaison avant / après
    - [x] Recherche de projets similaires
        - Bio Mapping (Christian Nold), Urban Emotions
          (Allemagne), Your Emotional City (Berlin),
          Emotional Maps (Příbram), Mappiness (UK)
    - [x] Modèle de données initial
        - Tables signalements, types_stress, zones, avec
          PostgreSQL et l'extension PostGIS
    - [x] Choix de la solution cartographique
        - Leaflet avec les tuiles OpenStreetMap, gratuit et
          sans clé API, plutôt que Google Maps
    - [x] Sketchs d'interface
        - Formulaire de signalement côté citoyen, dashboard avec carte de chaleur côté urbaniste
<!--- 
    - [x] Analyse de solutions existantes
        - Comparaison de trois outils similaires
    - [x] Prototype basse fidélité (Figma)
    - [ ] Validation utilisateur
        - Reportée à la semaine suivante
-->

### Décisions et ajustements

!!! info "Décisions"
    - Catégories de stress initiales proposées : danger perçu, confusion, surcharge sensorielle, inconfort, accessibilité (version qui sera revue en semaine 2)
    - Leaflet + OpenStreetMap ( a voir mapbox aussi ) retenu plutôt que Google Maps 
<!--- 
> À compléter uniquement si des choix structurants ont été faits
> ou si l’orientation du projet a évolué.

!!! info "Décisions"
    - Abandon de l’approche X jugée trop complexe
    - Reformulation de la problématique suite aux premières analyses

    - Aucune difficulté technique majeure cette semaine, phase de recherche et de conception
--> 

### Difficultés rencontrées

<!--- 
> À compléter uniquement si des obstacles ont eu un impact réel
> sur l’avancement du projet.

!!! warning "Difficultés"
    - Problème de configuration du plugin Mermaid
        - Confusion entre `mkdocs-mermaid2-plugin` (pip)
          et `mermaid2` (nom du plugin)
        - Résolu après nettoyage et configuration correcte dans `mkdocs.yml`
-->

## Semaine 2 (11 - 17 septembre)

### Objectifs de la période

- Redéfinir les catégories de problèmes signalables et leur échelle de gravité
- Concevoir le mécanisme de détection automatique de zone (école, hôpital, type de route, etc.)
- Développer un script pour calculer des poids de gravité justifiés à partir de données réelles, plutôt qu'estimés à l'intuition


### Travail réalisé

!!! abstract "Avancement"
    - [x] Redéfinition des catégories de problèmes
        - Passage de critères sensoriels (bruit, affluence) à des problèmes concrets et actionnables par une municipalité (trottoir absent, passage piéton absent,
        minuteur trop court, nid de poule, mobilier urbain manquant, etc.)
    - [x] Recherche de sources officielles pour justifier les poids de gravité
        - Guides municipaux et provinciaux (Vision Zéro Montréal, Longueuil, Vivre en Ville, OPHQ, CERIU), cadre Safe System Approach de la FHWA
    - [x] Développement d'un script Python pour calculer les
          poids à partir de données réelles
        - Script conçu et implémenté personnellement pour lire
          le jeu de données Collisions routières de la Ville de
          Montréal (218272 collisions) et le croiser avec les
          zones extraites d'OpenStreetMap
        - Script débogué et exécuté localement 
    - [x] Découverte de projets plus proches du projet
        - 311 Montréal, application officielle de la Ville
          permettant aux citoyens de signaler des problèmes
          urbains, sans scoring de gravité ni détection de
          zone
        - FixMyStreet (Royaume-Uni) et SeeClickFix
          (États-Unis), plateformes de signalement citoyen
          avec des catégories similaires, qui ont
          validé le choix de catégories concrètes et
          actionnables par une municipalité

### Décisions et ajustements

!!! info "Décisions"
    - Passage d'une interrogation Overpass en temps réel (pour
      l'analyse à grande échelle) à un extrait OSM local du
      Québec, l'API publique étant trop instable pour une
      requête couvrant l'île de Montréal au complet
    - Séparation du poids en trois facteurs distincts (base,
      zone, vulnérabilité) plutôt qu'un poids unique par zone,
      pour éviter qu'un problème mineur (ex. absence de banc)
      hérite du même poids qu'un problème de sécurité directe
      dans la même zone
    - Correction manuelle du poids de la zone autoroute, le
      taux calculé était artificiellement bas car la Ville de
      Montréal exclut les collisions autoroutières de son jeu
      de données ; le poids retenu s'appuie plutôt sur les
      guides de sécurité routière


### Difficultés rencontrées

!!! warning "Difficultés"
    - Le script réalisé pour lire le fichier de collisions de
      la Ville de Montréal et détecter les zones environnantes
      interrogeait initialement l'API Overpass en temps réel
      pour couvrir l'île de Montréal au complet
        - Cette partie du script provoquait des timeouts
          répétés du serveur public Overpass, même après avoir
          ajouté des tentatives automatiques dans le code
        - Résolu en modifiant le script pour télécharger un
          extrait OSM local du Québec (Geofabrik) et
          l'interroger avec geopandas plutôt qu'avec un
          service en ligne
    - Dans le fichier OSM(OpenStreetMap), les tags comme `amenity`, `leisure`
      et `shop` étaient absents en tant que colonnes directes
      et devaient être extraits du champ `other_tags`
        - Résolu en ajoutant une extraction par expression
          régulière dans le script avant le filtrage

## Semaine 3 (18 - 24 septembre)

### Objectifs de la période
- Réviser le score de gravité calculé en semaine 2, suite à un
  commentaire du superviseur sur la nécessité de différencier
  la gravité selon le contexte, pas seulement selon le type de
  problème ( Ajouter un facteur de pondération supplémentaire à la formule
  de calcul des poids)
- Trouver des échelles de pondération déjà établies et documentées dans la littérature en sécurité routière
- Organiser le parcours de signalement citoyen dans Figma.
- Définir les zones et les catégories de signalement de CivAlert. 


### Travail réalisé

!!! abstract "Avancement"
    - [x] Révision du score calculé en semaine 2
        - Le superviseur a souligné qu'un accident près d'une
          école devrait peser plus lourd qu'un accident sur une
          autoroute, celle-ci étant supposée être une zone
          protégée, ce que le score basé uniquement sur les
          taux de collision par zone ne reflétait pas
    - [x] Recherche d'échelles de pondération déjà utilisées et
          reconnues
        - Méthode EPDO (Equivalent Property Damage Only) du Highway Safety Manual
        - Cadre Safe System Approach de la FHWA
        - Étude de Toronto (Warsh, Rothman, Slater, 2009) sur les collisions près des écoles
        - Étude de Virginia Tech (Haus, Gabler) sur le risque de blessure des enfants piétons
    - [x] Créer maquette sur Figma pour l app citoyen
    - [x]  Définition des zones utilisées dans l’application :
        - École
        - Garderie
        - Station de transport
        - Piste cyclable
        - Rue résidentielle
        - Hôpital ou clinique
        - Parc ou aire de jeux
        - Résidence pour aînés ou CHSLD
    - [x]  Uniformisation des catégories entre les différentes zones 



### Décisions et ajustements

!!! info "Décisions"
    - Suppression de la catégorie « Autre problème », car elle serait difficile à analyser et Suppression de la question sur le fait d’avoir déjà été témoin d’un incident.
    -  Transformation de « 3 — Habitudes et ressenti » en une page défilante contenant :
          - Les habitudes de déplacement.
          - Le ressenti de l’utilisateur.
          - Le contexte d’utilisation du lieu.
          - La situation de l’utilisateur.
          - Les détails facultatifs.
    - Ajout d’une section de tranche d’âge dans « CivAlert — Créer un compte ».
    - Suppression du mode invité, afin que chaque signalement soit associé à un vrai compte




## Semaine 4 (25 septembre - 1er octobre)

### Objectifs de la période

- Faire l'interface destinée aux urbanistes sur Figma
- Comment traiter les zones ambiguës qui vont se superposer
- Comment identifier concrètement chaque zone (flags, etc.)
- decision du Framework à utiliser

### Travail réalisé

!!! abstract "Avancement"
    - [x] Maquette Figma du tableau de bord urbaniste
        - Vue d'ensemble avec indicateurs clés, carte des signalements, répartition par catégorie et évolution dans le temps
        - Page d'analyse avec carte de chaleur, indice de stress, analyse par heure et par groupe d'usagers, et classement des catégories prioritaires
        - Fiche détaillée d'une catégorie, qui explique pourquoi elle est prioritaire à partir des critères du score de gravité
        - Filtres par période et par territoire, et export des données
        - [Voir la maquette urbaniste](https://www.figma.com/proto/Sf1NtIFwe9d5tA5wvy7ltp/StressMap-%E2%80%94-App-Citoyen?node-id=146-2&starting-point-node-id=146%3A2)
        - [Voir la maquette utilisateur](https://www.figma.com/proto/Sf1NtIFwe9d5tA5wvy7ltp/StressMap-%E2%80%94-App-Citoyen?node-id=74-2&starting-point-node-id=74%3A2) 


## Semaine 5 (2 - 8 octobre)
 
### Objectifs de la période
 
- Tester la détection automatique des zones avec OpenStreetMap avant de commencer à coder l'application
### Travail réalisé
 
!!! abstract "Avancement"
    - [x] Petit prototype de test de la détection des zones
        - Carte où l'on choisit un point, puis affichage des zones OSM trouvées autour
        - Confirmation qu'OSM permet de reconnaître les 8 zones prévues
 
### Décisions et ajustements
 
!!! info "Décisions"
    - Garder plusieurs zones possibles pour un même endroit, et une correction manuelle si OSM se trompe
 
### Difficultés rencontrées
 
!!! warning "Difficultés"
    - Le serveur public Overpass n'était pas toujours disponible
        - Ce problème a mené à importer les données OSM localement dans l'application (semaine 8)

## Semaine 6 (9 - 15 octobre)

### Objectifs de la période

- Créer le projet CivAlert avec React et TypeScript
- Commencer l'intégration de la maquette Figma de l'application citoyenne
- Mettre en place la navigation entre les premiers écrans

### Travail réalisé

!!! abstract "Avancement"
    - [x] Création du projet frontend
        - Initialisation avec Vite, React et TypeScript
        - Ajout de React Router pour la navigation et de Lucide pour les icônes
    - [x] Intégration du style visuel de Figma
        - Ajout du logo, des illustrations et des icônes SVG
        - Reprise des couleurs principales de la maquette 
        - Uniformisation des en-têtes, boutons, cartes, espacements et arrondis
    - [x] Création des premiers écrans
        - Bienvenue, accès, création de compte, connexion, accueil et profil
        - Chaque écran est relié à sa route (`/`, `/acces`, `/creer-compte`, `/connexion`, `/accueil`, `/profil`)
        - Ajout d'un menu de navigation en bas de l'écran
    - [x] Première version de l'accueil
        - Affichage du nom de l'utilisateur
        - Ajout d'un état vide lorsque l'utilisateur n'a encore fait aucun signalement

### Décisions et ajustements

!!! info "Décisions"
    - React avec TypeScript pour construire une application qui pourra évoluer
    - Vite comme outil de développement, pour sa rapidité de démarrage et de rechargement
    - Un composant par écran dans `src/pages`, pour garder un code lisible
    - React Router pour changer d'écran sans recharger toute l'application

### Difficultés rencontrées

!!! warning "Difficultés"
    - Première utilisation de React et de TypeScript; Il a fallu comprendre les composants, les états, les imports et la navigation


## Semaine 7 (16 - 22 octobre)

### Objectifs de la période

- Relier l'application à une vraie base de données
- Créer un système d'inscription et de connexion sécurisé
- Mettre en place PostgreSQL avec PostGIS
- Préparer les tables nécessaires aux signalements

### Travail réalisé

!!! abstract "Avancement"
    - [x] Création du backend avec Express et TypeScript

    - [x] Mise en place de la base de données PostgreSQL avec l'extension PostGIS 

    - [x] Système d'authentification
        - Inscription et connexion avec adresse électronique, nom et tranche d'âge
        - Mots de passe hachés, jamais enregistrés en clair
        - Session conservée dans un cookie sécurisé et stockée dans PostgreSQL
    - [x] Connexion du frontend au backend
        - Les formulaires d'inscription et de connexion appellent maintenant l'API et l'accueil affiche les vraies informations de l'utilisateur
        - Les pages privées sont inaccessibles sans être connecté
        - Redirection vers la connexion lorsque l'utilisateur n'a pas de session valide

    - [x] Modèle de données des signalements
        - Tables pour les zones, les catégories, leurs associations et les signalements
        - Positions enregistrées en coordonnées géographiques avec PostGIS
        - 8 zones, 39 catégories standardisées et 78 associations entre zones et catégories

### Décisions et ajustements

!!! info "Décisions"
    - Architecture en trois parties
        - Frontend en React et TypeScript
        - Backend en Express et TypeScript
        - PostgreSQL et PostGIS pour les données et les calculs géographiques
    - Session conservée dans un cookie sécurisé plutôt que dans le stockage du navigateur, pour qu'elle ne soit pas accessible par du code JavaScript
    - Routes privées protégées, pour qu'un utilisateur non connecté ne puisse accéder à aucune donnée
    - Une même catégorie garde le même code dans toutes les zones, ce qui facilitera les analyses statistiques côté urbaniste

### Difficultés rencontrées

!!! warning "Difficultés"
    - La première version de la connexion acceptait n'importe quel mot de passe
        - Le formulaire redirigeait vers l'accueil sans jamais appeler l'API
        - Résolu en reliant le formulaire à la route de connexion, qui vérifie le mot de passe

## Semaine 8 (23 - 29 octobre)

### Objectifs de la période

- Développer le parcours de création d'un signalement
- Ajouter une carte et la géolocalisation au parcours de signalement
- Importer les données OpenStreetMap de Montréal dans la base
- Détecter automatiquement la zone où se trouve le signalement

### Travail réalisé

!!! abstract "Avancement"
    - [x] Page de localisation
        - Carte Leaflet avec OpenStreetMap
        - Position détectée par le navigateur, ou choisie manuellement en déplaçant le marqueur

    - [x] Importation des données OpenStreetMap dans PostGIS
        - Extraction de la zone de Montréal à partir de l'extrait OSM du Québec
        - Importation avec `osm2pgsql` et un script Lua personnalisé
        - 82 052 éléments utiles conservés (écoles, parcs, arrêts, pistes cyclables, etc.)
    - [x] Détection automatique de la zone
        - Recherche des 8 types de zones dans un rayon de 20 m autour du point
        - La zone la plus proche est proposée en premier, les autres restent disponibles comme zones secondaires
  

### Décisions et ajustements

!!! info "Décisions"
    - Données OSM importées localement plutôt que d'interroger l'API Overpass à chaque signalement
        - La détection est plus rapide et ne dépend pas d'un service public souvent instable
    - Rayon de détection limité à 20 m, pour éviter de proposer des lieux trop éloignés
    - Classement des zones uniquement par distance, sans pondération selon le type de zone


### Difficultés rencontrées

!!! warning "Difficultés"
    - Le premier classement combinait le type de zone et la distance
        - Un arrêt à 26 m pouvait être proposé avant un parc à 16 m
        - Résolu en classant les zones strictement par distance

## Semaine 9 (30 octobre - 5 novembre)
 
### Objectifs de la période
 
- Permettre à l'utilisateur de confirmer ou corriger la zone détectée
- Afficher les catégories qui correspondent à la zone choisie
- Conserver les informations tout au long du parcours de signalement
- preparer mise en commun 2

### Travail réalisé
 
!!! abstract "Avancement"
    - [x] Page de choix de la zone
        - Affichage des zones détectées avec leur distance
        - Bouton "La bonne zone n'apparaît pas ?" pour choisir manuellement parmi les 8 zones
    - [x] Page des catégories
        - Affichage des catégories correspondant à la zone choisie, chacune avec son icône
    - [x] Brouillon du signalement
        - Position, zone et catégorie conservées pendant tout le parcours
    - [x] Présentation à la mise en commun 2
        - [Voir la présentation](https://canva.link/ou0q9u3b5n0iihp)
 
### Décisions et ajustements
 
!!! info "Décisions"
    - Correction manuelle toujours possible, pour compenser les données OSM manquantes ou mal étiquetées
    - Signalement enregistré dans la base seulement une fois toutes les étapes validées, pour éviter les signalements incomplets
 
### Difficultés rencontrées
 
!!! warning "Difficultés"
    - Les données OSM peuvent être incomplètes ou incorrectes
        - En partie compensé par le choix manuel de la zone
        - Une mise à jour régulière du fichier OSM reste à prévoir
 

## Semaine 10 (6 - 12 novembre)
 
### Objectifs de la période
 
- Ajouter la recherche d'adresses à Montréal
### Travail réalisé
 
!!! abstract "Avancement"
    - [x] Recherche d'adresse
        - Importation des 345 966 adresses officielles de la Ville de Montréal dans la base
        - Suggestions d'adresses affichées pendant la saisie, puis recentrage de la carte sur l'adresse choisie
 
### Décisions et ajustements
 
!!! info "Décisions"
    - Adresses officielles de la Ville plutôt qu'un service externe, pour avoir des coordonnées précises
 
### Difficultés rencontrées
 
!!! warning "Difficultés"
    - Le téléchargement direct du fichier des adresses était refusé par le site de la Ville
        - Résolu en passant par l'API de données ouvertes de Montréal, avec une importation par lots

## Semaine 11 (13 - 19 novembre)
 
### Objectifs de la période
 
- Passer l'application citoyenne d'une application web à une application mobile
- Faire fonctionner l'application sur un téléphone, reliée au backend existant
### Travail réalisé
 
!!! abstract "Avancement"
    - [x] Création d'une application mobile avec React Native et Expo
        - Nouveau projet séparé, le backend Express et la base PostgreSQL restent les mêmes
    - [x] Conversion des écrans de compte
        - Bienvenue, accès, création de compte, connexion, accueil et profil
    - [x] Conversion du parcours de signalement
        - Carte native avec `react-native-maps` à la place de Leaflet
        - Géolocalisation du téléphone, recherche d'adresse, choix de la zone et de la catégorie
    - [x] Regroupement du code répété dans des composants réutilisables
    - [x] Test de l'application sur mon téléphone avec Expo Go
 
### Décisions et ajustements
 
!!! info "Décisions"
    - Réécrire l'application en React Native 
    - Conversion en deux étapes, d'abord les écrans de compte puis le parcours de signalement, pour tester au fur et à mesure
    - Conservation de la session par cookie, que le téléphone gère comme un navigateur, ce qui évite de modifier le backend
 
### Difficultés rencontrées
 
!!! warning "Difficultés"
    - Le téléphone n'arrivait pas à joindre l'API qui tournait sur l'ordinateur
        - Le réseau Wi-Fi bloquait les connexions entre appareils, et le partage de connexion ne donnait pas d'adresse utilisable
        - Résolu avec deux tunnels, Cloudflare pour l'API et ngrok pour Expo, qui passent par internet plutôt que par le réseau local
    - Plusieurs outils de la version web n'existent pas sur mobile
        - Leaflet, le stockage du navigateur et la géolocalisation du navigateur ont été remplacés par leurs équivalents mobiles
    - Conflit de versions entre librairies à l'installation
        - Résolu en configurant npm pour ignorer une dépendance utilisée seulement par la version web

## Semaine 12 (20 - 26 novembre)

### Objectifs de la période

- Rassembler l'application mobile et le serveur dans un seul projet
- Terminer le parcours de signalement, avec le formulaire, la photo et l'envoi
- Permettre au citoyen de suivre ses signalements
- Préparer la mise en commun 3 du 27 novembre

### Travail réalisé

!!! abstract "Avancement"
    - [x] Réorganisation du projet dans un seul dossier
        - Dossiers `server` et `mobile`, avec un `.gitignore`, un modèle de `.env` et un README d'installation
    - [x] Parcours de signalement complet en 5 étapes
        - Localisation, zone, catégorie, ressenti, puis confirmation avec un numéro de référence (par exemple SIG-2026-0042)
    - [x] Formulaire adapté à chaque zone et à chaque catégorie
        - Questions enregistrées dans la base de données plutôt que dans le code de l'application
        - Règles qui relient chaque question aux zones et aux catégories où elle doit être posée
        - Le serveur choisit automatiquement les bonnes questions selon ce que la personne signale
    - [x] Envoi d'un signalement par la nouvelle route `/api/reports`
        - Chaque réponse est vérifiée par le serveur selon le type de la question et ses choix
        - Le serveur refait lui-même la détection des zones autour du point
        - Signalement, zones et réponses enregistrés dans une seule transaction, tout ou rien
        - Si une réponse manque ou est invalide, rien n'est enregistré et l'application montre la question à corriger
        - Photo facultative envoyée ensuite et enregistrée sur le serveur avec un nom aléatoire
    - [x] Suivi pour le citoyen
        - Accueil avec les compteurs (envoyés, en cours, résolus) et les derniers signalements
        - Liste et détail de mes signalements
        - Carte qui montre aussi les signalements des autres citoyens, de façon anonyme
    - [x] Modèle de données complet
        - Signalements avec leurs zones détectées et leurs photos
        - Formulaire avec les questions, leurs règles et les réponses
        - Données de référence (82 052 lieux OSM, 345 966 adresses, 8 zones et 39 catégories)
    - [x] Deuxième version du formulaire après l'avoir testé sur des cas réels
        - Les questions ne sont plus communes à tous, chacune est posée seulement si elle a du sens pour la catégorie
        - Une question peut cibler une zone et une catégorie en même temps, par exemple le brigadier scolaire pour une traversée près d'une école
    - [x] Présentation à la mise en commun 3
        - [Voir la présentation](https://canva.link/vsss445tcpq28ww)

### Décisions et ajustements

!!! info "Décisions"
    - Questions du formulaire stockées dans la base, pour pouvoir les modifier sans republier l'application
    - Une question n'est posée que si elle a du sens pour la catégorie et si la réponse aide à décider quoi corriger
    - Une ligne par réponse dans la base, pour qu'un urbaniste puisse compter facilement les réponses, par exemple les traversées près des écoles avec un marquage effacé
    - Vérifications et détection des zones refaites par le serveur, pour ne pas dépendre de ce que l'application envoie
    - Nom aléatoire pour chaque photo, pour qu'on ne puisse pas deviner l'adresse des photos des autres
    - Prochaines étapes fixées pour la suite
        - Tester le formulaire
        - Regrouper les signalements proches
        - Développer le tableau de bord urbaniste
        - Ajouter le score de priorité et les filtres

### Difficultés rencontrées

!!! warning "Difficultés"
    - L'adresse du tunnel Cloudflare change à chaque relance, il faut la remettre dans l'application à chaque fois
        - Solution temporaire pour les tests, une version hébergée est prévue

## Semaine 13 (27 novembre - 3 décembre)

### Objectifs de la période

- Trouver une façon d'héberger le projet pour qu'il soit testable sans mon ordinateur
- Améliorer la page Carte
- Améliorer l'aspect visuel de l'application sans changer ses fonctionnalités
- Rendre le code plus lisible pour la suite du projet

### Travail réalisé

!!! abstract "Avancement"
    - [x] Recherche d'une solution d'hébergement
        - Plan proposé sans changer les technologies, avec la base PostgreSQL et PostGIS sur Supabase, le serveur Express sur Render et une version web de l'application sur Vercel
        - Analyse de la taille de la base, 1273 Mo en local, dont environ 920 Mo de tables temporaires de l'import OSM qui ne servent pas à l'application
    - [x] Simulateur iPhone avec Xcode
        - L'application tourne directement sur le Mac, sans tunnel
        - Les changements s'affichent tout de suite à chaque enregistrement
    - [x] Filtres sur la page Carte
        - Filtres rapides (mes signalements, 7 derniers jours, en cours, résolus)
        - Filtres par zone et par catégorie, avec le nombre de filtres actifs
        - Fiche du signalement affichée en bas quand on touche un point
        - Icône de la catégorie sur chaque point
        - Carte centrée sur Montréal ou sur la position de l'utilisateur
    - [x] Nouvel aspect visuel de certains écrans
        - Nouveau style pour les écrans du signalement
        - Flèches de retour sur les écrans de connexion et d'inscription
    - [x] Mise à jour du README

### Décisions et ajustements

!!! info "Décisions"
    - Pas d'hébergement pour le moment
    - Changements visuels limités à l'affichage


### Difficultés rencontrées

!!! warning "Difficultés"
    - La base faisait 1273 Mo, alors que le plan gratuit de Supabase est limité à 500 Mo
        - Les données vraiment utilisées font environ 345 Mo, ce qui entre dans la limite
    - Le simulateur ne démarrait pas, le Terminal n'utilisait pas encore Xcode
        - Résolu avec `xcode-select`

## Semaine 14 (4 - 10 décembre)

### Objectifs de la période

- Rassembler les 4 étapes du signalement dans une seule page dynamique, comme suggéré par le superviseur
- Permettre de rejoindre un problème déjà signalé au lieu de créer un doublon
- Alléger le formulaire
- Rendre l'application plus accueillante

### Travail réalisé

!!! abstract "Avancement"
    - [x] Signalement sur une seule page dynamique
        - La carte reste toujours visible et un panneau en bas change à chaque étape (lieu, zone, problème, ressenti)
        - Les étapes terminées restent visibles et peuvent être modifiées
        - Les signalements autour du lieu s'affichent sur la carte et se filtrent au fur et à mesure (zone, puis catégorie)
    - [x] Option "moi aussi" pour rejoindre un problème déjà signalé
        - Le citoyen touche un signalement proche et voit un résumé anonyme (nombre de personnes, stress moyen, problème le plus cité)
        - On ne lui pose que les questions sur son expérience, le problème étant déjà décrit
        - Le signalement rejoint garde le lien vers le signalement d'origine et apparaît dans Mes signalements avec le badge Rejoint
    - [x] Formulaire allégé et amélioré
        - Questions séparées en deux groupes, décrire le problème et décrire son expérience
    - [x] Recherche de lieux par leur nom, en plus des adresses, avec les données OSM
        - Par exemple une station de métro, une école ou un parc
    - [x] Noisette, la mascotte de l'application
        - Un écureuil dessiné en SVG et animé (queue, respiration, clignement, saut)
        - Il accompagne le citoyen sur l'accueil, le signalement, la confirmation, la carte et le profil
        - Ses phrases et son humeur changent selon l'étape, le problème et le niveau de stress
    - [x] Mise à jour du README

### Décisions et ajustements

!!! info "Décisions"
    - Ne jamais montrer qui a signalé un problème, seulement un résumé
    - Un "moi aussi" compte comme un signalement de la personne, pour qu'elle puisse suivre le problème
    - Les signalements de la même catégorie au même endroit sont regroupés en une seule bulle avec un chiffre
    - Noisette fait uniquement partie de l'application mobile, sans changement au serveur ni à la base

### Difficultés rencontrées

!!! warning "Difficultés"
    - Passer de 4 écrans à une seule page sans perdre la logique existante (détection de zone, catégories, questions, envoi)
        - Résolu en gardant les mêmes appels au serveur et en changeant seulement l'enchaînement à l'écran

## Semaine 15 (11 - 17 décembre)

### Objectifs de la période

- Faire en sorte que Noisette et l'échelle de stress représentent vraiment ce que vit le citoyen
- Finaliser l'aspect visuel de l'application
- Développer le site web des urbanistes, avec les statistiques, la carte et le score de priorité
- Préparer la présentation finales

### Travail réalisé

!!! abstract "Avancement"
    - [x] Noisette exprime mieux le stress
        - Une humeur par niveau de stress, du malaise léger au niveau 1 jusqu'à la panique au niveau 5
        - Sourcils froncés et goutte de sueur au niveau 3, dents serrées, sueur et queue gonflée au niveau 4, yeux grands ouverts et bouche ouverte au niveau 5
        - Nouvelles phrases pour les niveaux 4 et 5, 
        - Noisette agrandi sur tous les écrans
    - [x] Nouveaux visages de l'échelle de stress
        - Couleurs du jaune pâle au rouge, sans vert pour que le niveau 1 ne paraisse pas content
        - Expression de plus en plus tendue à chaque niveau
    - [x] Noisette ajouté sur les pages de bienvenue, de connexion et d'inscription
        - Ses phrases réagissent au champ rempli et il ferme les yeux pendant la saisie du mot de passe
    - [x] Page de bienvenue améliorée
    - [x] Questions facultatives repliables, avec une flèche pour les afficher
    - [x] Retrait des questions sur le moment de la journée
    - [x] Problèmes regroupés en bulles sur l'onglet Carte de l'application
    - [x] Site web des urbanistes, en React avec Vite
        - Connexion réservée aux comptes urbanistes
        - Vue d'ensemble avec les chiffres clés (signalements, citoyens, stress moyen, part de stress élevé)
        - Graphiques par semaine, par niveau de stress, par catégorie et par zone
        - Tableau des signalements, avec les "moi aussi" regroupés sous le signalement d'origine
        - Carte des problèmes, avec des bulles dont la taille dépend du nombre de personnes
        - Page des priorités avec un score sur 25 et son explication
        - Filtres par période, catégorie, zone et statut
        - Regroupement des signalements de la même catégorie à moins de 25 m
    - [x] Nettoyage des migrations du formulaire en un seul fichier

### Décisions et ajustements

!!! info "Décisions"
    - Aux niveaux 4 et 5, Noisette montre le stress vécu au lieu de rester calme, pour que le citoyen se sente compris
    - Rôle urbaniste ajouté aux comptes, vérifié par le serveur à chaque demande du site
    - Score de priorité calculé avec 5 facteurs notés de 1 à 5
        - Fréquence, selon le nombre de personnes différentes
        - Intensité, selon le stress moyen
        - Persistance, selon le temps entre le premier et le dernier signalement
        - Vulnérabilité, selon la zone (école ou garderie, résidence pour aînés ou hôpital, transport, piste cyclable)
        - Proximité, selon la distance au lieu sensible le plus proche
    - Score sur 25 classé en 4 niveaux (critique, sérieux, modéré, faible)
    - Fréquence, intensité et persistance calculées à partir des signalements, puisque les questions qui servaient à les mesurer ont été retirées
    - Recharts pour les graphiques et Leaflet pour la carte du site
    - Seules les questions encore utilisées sont gardées dans les migrations, l'ancienne version reste dans l'historique git

### Difficultés rencontrées

!!! warning "Difficultés"
    - Certains signalements n'avaient pas de nom de lieu, par exemple une entrée de métro sans nom dans OSM
        - Résolu en affichant la station la plus proche, ou sinon l'adresse la plus proche
    - Plusieurs migrations successives modifiaient les mêmes questions du formulaire
        - Remplacées par une seule migration, vérifiée sur une base neuve
