---
title: Travail réalisé
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Références

Cette page rassemble les principales sources utilisées dans le projet, et explique comment chacune a contribué au travail réalisé.

<!---
> :bulb: Cette page rassemble les **principales sources et ressources utilisées dans le cadre du projet**.  
> 
> Elle permet également de préciser **comment ces ressources ont contribué au travail réalisé**.


## Références utilisées


> Selon la nature du projet, vous pouvez notamment référencer :
>
> * articles scientifiques ou techniques ;
> * livres et ouvrages de référence ;
> * documentation officielle ;
> * normes et spécifications ;
> * bibliothèques, frameworks et outils importants ;
> * jeux de données et API ;
> * projets ou solutions existantes étudiées ;
> * rapports, études ou publications institutionnelles ;
> * ressources Web pertinentes.
>
> Il n'est pas nécessaire de répertorier chaque page consultée. Privilégiez les références qui ont **réellement soutenu, orienté ou influencé votre travail**.

### Présentation des références

> Pour chaque référence importante, fournissez :
>
> * les informations permettant d'identifier et de retrouver la source ;
> * une courte justification de **1 à 2 phrases** expliquant son rôle dans le projet.
>
> La justification peut notamment indiquer si la référence a servi à :
>
> * comprendre le problème ;
> * comparer des approches ;
> * orienter un choix technique ;
> * concevoir ou implémenter une solution ;
> * définir une méthode d'évaluation ;
> * interpréter des résultats.

### Exemple

> **Mozilla Developer Network.** *Web APIs*.
> https://developer.mozilla.org/
>
> Cette documentation a été utilisée comme référence principale pour comprendre le fonctionnement des API Web exploitées dans l'application et valider certains choix d'implémentation.

> **Nom de l'auteur.** *Titre de l'article*. Nom de la publication, année.
>
> Cet article a permis de comparer différentes approches au problème étudié et a contribué au choix de la méthode retenue dans le projet.

## Utilisation de l'intelligence artificielle

> Documentez les principaux usages de **systèmes d'intelligence artificielle générative ou d'assistants basés sur des modèles de langage** dans le cadre du projet.
>
> L'objectif n'est pas de retranscrire l'ensemble des conversations ou requêtes effectuées, mais de rendre explicite **le rôle joué par ces outils dans votre démarche**.

### Pour chaque outil utilisé

> Indiquez, lorsque pertinent :
>
> * le nom de l'outil ou du modèle utilisé ;
> * les principales tâches pour lesquelles il a été employé ;
> * la manière dont les résultats produits ont été vérifiés, adaptés ou intégrés au projet ;
> * les limites ou problèmes rencontrés lors de son utilisation.

### Exemple

> **ChatGPT — OpenAI**
>
> Utilisé principalement pour explorer différentes stratégies de traitement des données et générer des pistes d'implémentation. Les propositions obtenues ont été vérifiées à partir de la documentation officielle et adaptées à l'architecture du projet avant leur intégration.

> **GitHub Copilot**
>
> Utilisé ponctuellement pour assister la rédaction de code répétitif et de tests. Le code généré a été révisé et testé par l'équipe avant d'être conservé dans le projet.

-->

### Recherche de projets similaires

**Christian Nold.** *Bio Mapping / Emotional Cartography*.
biomapping.net (http://biomapping.net) (2004–).

Projet de reference pour la cartographie des emotions en ville,
combinant capteurs de reponse galvanique de la peau et GPS. A
servi a situer ce projet par rapport aux approches existantes et
a identifier leurs limites (methode difficile a reproduire,
dependante de capteurs biometriques).

**SeeClickFix.** *Citizen reporting platform*.
[seeclickfix.com](https://seeclickfix.com) (2008–).
[Voir la carte en direct](https://seeclickfix.com/web_portal/WAE8vSooYm9Yc9YRgEETwygF/issues/map?lat=41.311163293648626&lng=-72.92225341955579&max_lat=41.31156321086454&max_lng=-72.92150776544989&min_lat=41.31076337397945&min_lng=-72.9229990736617&zoom=19)


Plateforme de signalement citoyen utilisee aux Etats-Unis,
avec des categories proches de celles retenues dans ce projet
(nid de poule, trottoir endommage, eclairage, signalisation,
rampe d'acces). A valide le choix de categories concretes et
actionnables par une municipalite.

**FixMyStreet.** *Citizen reporting platform, open source*.
[fixmystreet.com](https://www.fixmystreet.com) (2007–).

Plateforme de signalement citoyen utilisee au Royaume-Uni,
open source, utilisant le protocole Open311 pour router les
signalements vers les autorites municipales.

**Ville de Montréal.** *311 Montréal, application officielle*.
[montreal.ca](https://montreal.ca/articles/signaler-un-probleme-avec-lapplication-montreal-services-aux-citoyens-22485)
[App Store](https://apps.apple.com/ca/app/311-montr%C3%A9al/id1280592582?l=fr-CA)

Application officielle de la Ville de Montreal permettant aux
citoyens de signaler des problemes urbains

## Pondération par les normes (semaine 2)

**Ville de Montréal.** *Plan d'action Vision Zéro*.
https://montreal.ca/articles/vision-zero-se-deplacer-en-securite-pied-en-velo-et-en-auto-14584

Utilisé pour identifier les amenagements prioritaires en matiere
de securite pietonne (ilots refuges, saillies de trottoir, zones
scolaires) et justifier le poids attribue a certaines categories
de problemes.

**Ville de Longueuil.** *Guide d'implantation des passages pour
piétons* (2023).
https://cms.longueuil.quebec/sites/default/files/medias/documents/2023-08/Guide%20implantation%20passages%20pi%C3%A9tons.pdf

Consulté pour comprendre les normes municipales entourant
l'implantation des passages pietons et appuyer le poids eleve
attribue a cette categorie.

**Vivre en Ville.** *Traverses piétonnes surélevées et trottoirs
traversants, priorité piéton* (mars 2017).
https://carrefour.vivreenville.org/storage/app/media/publications/Articles-de-fond-Encyclopedique/intersection-conviviale/traverses-pietonnes-surelevees-et-trottoirs-traversants-priorite-pieton.pdf

Utilisé pour appuyer la ponderation des categories liees aux
trottoirs.

**Office des personnes handicapées du Québec.** *Guide
d'accompagnement, mobilier urbain* (2019).
https://cdn-contenu.quebec.ca/cdn-contenu/adm/org/ophq/Administration/Guides/Accessibilite-mobilier-urbain.pdf

Consulté pour ponderer les categories liees au mobilier urbain
(bancs, poubelles), peu couvertes par les guides de securite
routiere.

**CERIU.** *Guide de bonnes pratiques de réparation de nids de
poule* (2010).
https://ceriu.qc.ca/system/files/2018-06/GUIDE-de-bonnes-pratiques-de-reparation-de-nids-de-poule.pdf

Utilisé pour confirmer la reconnaissance municipale du nid de
poule comme probleme d'entretien recurrent.

**Direction de santé publique de Montréal.** *Rapport synthèse
sur les collisions impliquant des piétons*.
https://collections.banq.qc.ca/document/s/t/1kieDjKbHUajctklpe9XMQ

Source du constat qu'a volume de circulation egal, les
intersections situees sur des arteres comptent 2.4 fois plus de
pietons blesses que les intersections locales. A justifie
l'ajustement de poids applique aux boulevards.

## Pondération par les données réelles (semaine 2)

**Ville de Montréal / Données Québec.** *Collisions routières*.
https://donneesquebec.ca/recherche/dataset/vmtl-collisions-routieres

Jeu de donnees geolocalisees de 218272 collisions survenues
depuis 2012 (CSV/GeoJSON, licence CC BY 4.0). Croise avec les
types de zones OSM pour calculer un taux de victimes pietonnes
par type de zone, servant de base quantitative a l'ajustement de
poids.

## Échelles de pondération reconnues (semaine 3)

**Warsh, J., Rothman, L., Slater, M., Steverango, C. et Howard, A.** *Are school zones effective? An examination of motor vehicle versus child pedestrian crashes near schools*. Injury Prevention, 15(4), 226-229 (2009).
[injuryprevention.bmj.com](https://injuryprevention.bmj.com/content/15/4/226)

Étude sur les collisions impliquant des enfants piétons à Toronto, qui montre qu'elles sont plus nombreuses près des écoles. A justifié le coefficient de vulnérabilité ajouté en semaine 3, puis le poids maximum donné aux écoles et garderies dans le score de priorité.

**Federal Highway Administration.** *The Safe System Approach*.
[highways.dot.gov](https://highways.dot.gov/safety/zero-deaths/safe-system-approach-toward-zero-traffic-deaths)

Cadre de sécurité routière qui donne la priorité aux usagers les plus vulnérables, comme les enfants, les aînés et les piétons. A justifié l'idée générale du facteur de vulnérabilité, appliqué aussi aux hôpitaux et aux résidences pour aînés.

**Haus, S. H. et Gabler, H. C.** *Development of an Injury Risk Curve for Child Pedestrians in the U.S.* Virginia Tech.
[ibrc.osu.edu](https://ibrc.osu.edu/wp-content/uploads/2019/02/Haus_Development-of-an-Injury-Risk-Curve-for-Child-Pedestrian.pdf)

Étude qui explique pourquoi les enfants sont blessés plus gravement lors d'une collision, à cause de leur taille. A complété l'étude de Toronto pour justifier le poids plus élevé des zones fréquentées par des enfants.

**Federal Highway Administration.** *Crash Costs for Highway Safety Analysis*, rapport FHWA-SA-17-071 (2018).
[highways.dot.gov](https://highways.dot.gov/sites/fhwa.dot.gov/files/2022-06/fhwasa17071.pdf)

Présente la méthode EPDO (Equivalent Property Damage Only), qui donne à chaque collision un poids selon sa gravité. A inspiré l'échelle du premier score de gravité des semaines 2 et 3. Elle n'est plus utilisée dans le score de priorité final, qui se base sur les signalements des citoyens.

## Données utilisées dans l'application
 
**Ville de Montréal.** *Adresse ponctuelle*, données ouvertes (licence CC BY 4.0).
[donnees.montreal.ca](https://donnees.montreal.ca/dataset/adresses-ponctuelles)
 
Source des 345 966 adresses importées dans la base pour la recherche d'adresse. Récupérées avec l'API CKAN du portail, le téléchargement direct du fichier étant refusé.
 
**Contributeurs OpenStreetMap.** *OpenStreetMap* (licence ODbL), extrait du Québec fourni par Geofabrik.
[openstreetmap.org](https://www.openstreetmap.org), [download.geofabrik.de](https://download.geofabrik.de/north-america/canada/quebec.html)
 
Source des 82 052 lieux utilisés pour détecter la zone d'un signalement (écoles, hôpitaux, stations, parcs), pour la recherche de lieux par leur nom et pour la distance aux lieux sensibles dans le score de priorité.
 
## Outils et bibliothèques
 
**PostgreSQL et PostGIS.**
[postgresql.org](https://www.postgresql.org), [postgis.net](https://postgis.net)
 
Base de données du projet. PostGIS fait les calculs géographiques (détection des zones, distances, regroupement des signalements proches avec `ST_ClusterDBSCAN`).
 
**osm2pgsql.**
[osm2pgsql.org](https://osm2pgsql.org)
 
Outil utilisé pour importer l'extrait OpenStreetMap dans PostgreSQL, avec un script Lua qui ne garde que les lieux utiles au projet.
 
**Express et TypeScript.**
[expressjs.com](https://expressjs.com), [typescriptlang.org](https://www.typescriptlang.org)
 
Serveur du projet, qui gère les comptes, la détection des zones, la vérification des réponses et les statistiques du site des urbanistes.
 
**React Native et Expo.**
[reactnative.dev](https://reactnative.dev), [expo.dev](https://expo.dev)
 
Utilisés pour l'application mobile, avec accès au GPS et à l'appareil photo du téléphone.
 
**React, Vite, Leaflet et Recharts.**
[react.dev](https://react.dev), [vite.dev](https://vite.dev), [leafletjs.com](https://leafletjs.com), [recharts.org](https://recharts.org)
 
Utilisés pour le site des urbanistes, Leaflet pour la carte et Recharts pour les graphiques.
 
**Figma.**
[figma.com](https://www.figma.com)
 
Utilisé pour les premières maquettes de l'application citoyenne et du tableau de bord des urbanistes.

## Utilisation de l'intelligence artificielle

Un assistant d'intelligence artificielle a été utilisé comme aide 


