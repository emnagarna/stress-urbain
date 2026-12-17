---
title: Vue d'ensemble du projet
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Vue d'ensemble du projet

!!! info "Informations générales"
    **Session**: Automne 2026  
    **Auteur(s)**: Emna Garna (20262504)  
    **Thème(s)**: Cartographie du stress urbain.  
    **Superviseur(s)**: Louis-Édouard Lafontant  
    **Code du projet**: [github.com/ceduni/stress-urbain](https://github.com/ceduni/stress-urbain)

## Description du projet

<!--:bulb: N'oubliez pas d'effacer ou mettre en commentaires les notes (`>`) en début de section-->


### Contexte

<!--
> Présentez le contexte général dans lequel s’inscrit votre projet (social, organisationnel, technologique, éducatif, environnemental, etc.).-->

Les environnements urbains sont conçus à partir de plans, de normes et de modèles qui capturent difficilement l'expérience vécue des usagers. Certaines situations qui génèrent du stress, comme un danger perçu, de la confusion ou un inconfort, ne sont pas visibles lors de la conception et sont difficiles à mesurer après coup. Ce projet vise à combler cet écart en permettant aux citoyens de signaler les moments de stress vécus dans l'espace urbain, afin de produire une représentation collective et exploitable par les urbanistes, les ingénieurs et les décideurs.


### Problématique

<!-- 
> Décrivez le problème central ou la question de recherche que votre projet cherche à adresser, pourquoi s'y intéresser et les faiblesses des solutions actuelles. 
> Le problème doit pouvoir être compris indépendamment de la solution envisagée.
-->

Comment capter, structurer et analyser des expériences subjectives et localisées, le stress vécu, pour en faire des indicateurs utiles à la conception et à l'amélioration des environnements urbains ?
 
Les approches existantes de cartographie émotionnelle, comme le projet Bio Mapping de Christian Nold, reposent souvent sur des capteurs biométriques ou sur des méthodes difficiles à reproduire d'une ville à l'autre. Les plateformes de signalement citoyen, comme 311 Montréal ou FixMyStreet, recueillent des problèmes urbains mais ne mesurent pas le stress vécu et n'aident pas à décider quoi corriger en premier.

### Proposition et objectifs

<!-- 
> Présentez votre proposition de projet et les objectifs visés. Expliquez en quoi votre approche répond à la problématique identifiée. 
> Assurez-vous d'avoir, dans la mesure du possible, des objectifs mesurables, raisonnnables dans le temps et non redondants entre eux.
-->

Le projet propose CivAlert, une plateforme à deux volets.
 
- **Une application mobile pour les citoyens**, qui leur permet de signaler un problème urbain concret (passage piéton absent, trottoir endommagé, temps de traversée trop court, nid-de-poule, éclairage, etc.) et le stress qu'il leur a causé.
- **Un site web pour les urbanistes**, qui leur permet de voir les signalements sur une carte, de suivre des statistiques et de savoir quels problèmes traiter en priorité.
 
Contrairement à une approche basée sur le ressenti général (bruit, affluence), les catégories de problèmes correspondent à des enjeux qu'une municipalité peut directement corriger.

Objectifs du projet :

* Collecter des signalements de stress géolocalisés auprès des citoyens, sur téléphone.
* Détecter automatiquement le type de lieu autour du signalement (école, garderie, hôpital, station de transport, piste cyclable, etc.) pour ne proposer que les catégories de problèmes qui ont du sens à cet endroit.
* Poser un formulaire adapté à chaque catégorie, avec seulement les questions utiles pour décider quoi corriger.
* Éviter les doublons en permettant au citoyen de rejoindre un problème déjà signalé près de lui ("moi aussi").
* Donner aux urbanistes une vue d'ensemble (chiffres clés, graphiques, carte) et un score de priorité expliqué pour chaque problème.

### Méthodologie

<!--
> Expliquez comment vous comptez aborder le projet : démarche générale, grandes étapes prévues, itérations, types de validations envisagées.
-->

* **Démarche itérative.** Le projet a avancé par étapes d'une semaine, avec une validation régulière auprès du superviseur et lors des mises en commun. Plusieurs choix ont été revus en cours de route, par exemple le passage d'une application web à une application mobile en React Native, ou le regroupement du signalement sur une seule page.
* **Détection de zone.** Les lieux d'OpenStreetMap pour Montréal (82 052 lieux) sont importés dans PostgreSQL avec PostGIS. À chaque signalement, le serveur cherche les types de zones à moins de 20 m du point et propose le plus proche, que le citoyen peut corriger.
* **Recherche du lieu.** Le citoyen peut utiliser sa position, chercher une adresse parmi les 345 966 adresses officielles de la Ville de Montréal, chercher un lieu par son nom ou toucher la carte.
* **Formulaire adapté.** Les questions sont stockées dans la base avec des règles qui les relient aux zones et aux catégories. Le serveur choisit les bonnes questions et vérifie chaque réponse avant d'enregistrer le signalement.
* **Regroupement.** Les "moi aussi" sont rattachés au signalement d'origine. Sur le site des urbanistes, les problèmes de la même catégorie à moins de 25 m sont regroupés en un seul lieu avec PostGIS.
* **Score de priorité.** Chaque lieu reçoit un score sur 25, la somme de 5 facteurs notés de 1 à 5.
    * **Fréquence**, selon le nombre de personnes différentes qui ont signalé le problème.
    * **Intensité**, selon le stress moyen déclaré.
    * **Persistance**, selon le temps écoulé entre le premier et le dernier signalement.
    * **Vulnérabilité**, selon le type de zone (école ou garderie, hôpital ou résidence pour aînés, transport, piste cyclable).
    * **Proximité**, selon la distance au lieu sensible le plus proche (école, garderie, hôpital, résidence pour aînés).
 
    Le score classe les problèmes en 4 niveaux (critique, sérieux, modéré, faible). Le facteur de vulnérabilité s'appuie sur les recherches des premières semaines, le cadre Safe System de la FHWA et l'étude de Toronto sur les collisions près des écoles (voir [Références](references.md)).

### Validation et évaluation
 
* **Tests du parcours complet** à chaque étape, sur le simulateur iPhone et sur mon téléphone, de la création de compte jusqu'à l'envoi d'un signalement et son affichage sur le site des urbanistes.
* **Vérifications automatiques** avec TypeScript sur l'application, le serveur et le site, avant chaque envoi sur git.
* **Vérification des données**, par exemple les migrations testées sur une base neuve pour confirmer qu'elles donnent le même formulaire que la base actuelle.
* **Retours du superviseur et des mises en commun**, qui ont mené à plusieurs changements (facteur de vulnérabilité, page de signalement dynamique, "moi aussi").
* **Limite actuelle.** L'application n'a pas encore été testée par d'autres citoyens. Les signalements actuels sont des données de test, donc les statistiques et le score servent à démontrer la méthode plutôt qu'à décrire la situation réelle à Montréal.
 
 
## Échéancier
 
!!! info
    Le suivi complet est disponible dans la page [Suivi de projet](suivi.md).
 
| Activités | Début | Fin | Livrable | Statut |
|---|---|---|---|---|
| Recherche, projets similaires et catégories de problèmes | 4 sept. | 24 sept. | Catégories et zones, sources de pondération | Terminé |
| Maquettes de l'application et du tableau de bord | 18 sept. | 1er oct. | Maquettes Figma | Terminé |
| Première version web (comptes, base de données, détection de zone) | 2 oct. | 5 nov. | Application web et serveur | Terminé |
| Recherche d'adresse et passage à React Native | 6 nov. | 19 nov. | Application mobile | Terminé |
| Formulaire adapté, envoi et suivi des signalements | 20 nov. | 26 nov. | Parcours de signalement complet, mise en commun 3 | Terminé |
| Carte avec filtres, nouvel aspect visuel | 27 nov. | 3 déc. | Application mise à jour sur git | Terminé |
| Page de signalement dynamique, "moi aussi", Noisette | 4 déc. | 10 déc. | Nouvelle page de signalement | Terminé |
| Site des urbanistes et score de priorité | 11 déc. | 17 déc. | Site web des urbanistes | Terminé |
| Hébergement et tests avec plusieurs citoyens | | | Version testable en ligne | À faire |
