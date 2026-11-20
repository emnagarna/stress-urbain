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

## Semaine 1 (4–10 Septembre)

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

## Semaine 2 (11–17 Septembre)

### Objectifs de la période

- Redéfinir les catégories de problèmes signalables et leur échelle de gravité
- Concevoir le mécanisme de détection automatique de zone (école, hôpital, type de route, etc.)
- Développer un script pour calculer des poids de gravité justifiés à partir de données réelles, plutôt qu'estimés à l'intuition


### Travail réalisé

!!! abstract "Avancement"
    - [x] Redéfinition des catégories de problèmes
        - Passage de critères sensoriels (bruit, affluence) à des problèmes concrets et actionnables par une municipalité (trottoir absent, passage piéton absent,
        minuteur trop court, nid de poule, mobilier urbain manquant, etc.)
    - [x] Recherche de sources officielles pour   justifier lespoids de gravité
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

## Semaine 3 (18–24 septembre)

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
        - [Voir la maquette urbaniste ] https://www.figma.com/proto/Sf1NtIFwe9d5tA5wvy7ltp/StressMap-%E2%80%94-App-Citoyen?node-id=146-2&starting-point-node-id=146%3A2
        - [Voir la maquette utilisateur ] https://www.figma.com/proto/Sf1NtIFwe9d5tA5wvy7ltp/StressMap-%E2%80%94-App-Citoyen?node-id=74-2&starting-point-node-id=74%3A2 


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