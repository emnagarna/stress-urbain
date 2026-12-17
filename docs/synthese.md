---
title: Synthèse
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Synthèse

Cette page résume le projet CivAlert, des études du début de session jusqu'au bilan final. Le détail semaine par semaine se trouve dans la page [Suivi](suivi.md).

## 1. Études préliminaires

### Du ressenti au problème concret

Le projet est parti de l'idée de cartographier le stress urbain. Les premières catégories étaient sensorielles (bruit, affluence), mais elles décrivaient un ressenti général sur lequel une ville peut difficilement agir. L'étude de plateformes de signalement existantes (311 Montréal, SeeClickFix, FixMyStreet) a mené à un changement de direction. Le citoyen signale un **problème concret** (passage piéton absent, trottoir endommagé, temps de traversée trop court, nid-de-poule, éclairage) et dit **quel stress il lui a causé**. Chaque signalement relie ainsi une expérience vécue à quelque chose qu'une municipalité peut corriger.

### Besoins des utilisateurs

Le projet vise deux types d'utilisateurs. Le citoyen a besoin de signaler un problème rapidement, sur place, sans répondre à des questions qui ne le concernent pas. L'urbaniste a besoin de savoir quels problèmes touchent le plus de monde, où ils se trouvent et lesquels traiter en premier. Aucune entrevue ni aucun sondage n'a été fait. Ces besoins ont été définis à partir de l'étude des plateformes existantes, de mon expérience de citoyenne à Montréal et des commentaires du superviseur.

### Zones et catégories

Une même rue ne pose pas les mêmes problèmes près d'une école, d'une station de métro ou d'un hôpital. Le projet a donc défini 8 types de zones et 39 catégories de problèmes, avec les catégories possibles dans chaque zone. Une même catégorie garde le même code dans toutes les zones, pour pouvoir comparer les zones entre elles dans les analyses.

### Pondération de la gravité

Pour savoir quels problèmes sont les plus graves, deux approches ont été combinées dès les premières semaines.

- **Une approche quantitative.** Un script Python a croisé les 218 272 collisions du jeu de données de la Ville de Montréal avec les zones OpenStreetMap, pour calculer un taux de victimes piétonnes par type de zone.
- **Une approche par les normes.** Des guides municipaux et provinciaux (Vision Zéro Montréal, Longueuil, Vivre en Ville, OPHQ, CERIU) ont servi à justifier le poids de chaque catégorie.

Le superviseur a ensuite fait remarquer qu'un problème près d'une école devrait peser plus lourd qu'un problème sur une autoroute, même si l'autoroute compte plus de collisions. Ce commentaire a mené à un **facteur de vulnérabilité**, appuyé sur le cadre Safe System de la FHWA et sur une étude de Toronto montrant que les collisions avec des enfants sont plus nombreuses près des écoles. Ce facteur est resté au cœur du score de priorité final.

### Prototypes exploratoires

- **Maquettes Figma** de l'application citoyenne et du tableau de bord des urbanistes, pour fixer le parcours de signalement et les informations utiles aux urbanistes avant de coder.
- **Petit prototype de détection de zone**, pour vérifier qu'on pouvait trouver le type de lieu autour d'un point avant de l'intégrer à l'application.
- **Maquette cliquable de la page de signalement dynamique**, validée avant de remplacer les 4 écrans de la première version.

### Choix techniques

- **OpenStreetMap importé localement** plutôt que l'API Overpass, qui était trop instable pour couvrir tout Montréal et trop lente pour être appelée à chaque signalement.
- **PostgreSQL avec PostGIS**, pour faire les calculs géographiques (distances, zones autour d'un point, regroupements) directement dans la base.
- **Les adresses officielles de la Ville** (345 966 adresses) plutôt qu'un service externe, pour avoir des coordonnées précises et gratuites.
- **Une application mobile en React Native** plutôt qu'un site web, après une première version web. Le téléphone donne accès au GPS et à l'appareil photo, et c'est là que le citoyen se trouve quand il vit le problème.

## 2. Réalisation

Le projet est composé de trois parties qui partagent la même base de données.

### Application mobile des citoyens

- **Signalement sur une seule page dynamique.** La carte reste visible pendant que le citoyen choisit le lieu, la zone, le problème, puis répond au formulaire. Les signalements autour de lui s'affichent et se filtrent au fur et à mesure. Cette organisation vient d'une suggestion du superviseur, pour remplacer les 4 écrans séparés de la première version.
- **Recherche du lieu** par la position GPS, par une adresse, par le nom d'un lieu (station, école, parc) ou en touchant la carte.
- **Détection automatique de la zone** à moins de 20 m du point, que le citoyen peut corriger.
- **Formulaire adapté** à chaque zone et à chaque catégorie. Une question n'est posée que si elle a du sens pour ce problème et si la réponse aide à décider quoi corriger. Les questions facultatives sont repliées pour alléger le formulaire.
- **"Moi aussi"**, pour rejoindre un problème déjà signalé à proximité. Le citoyen voit un résumé anonyme, et on ne lui demande que de décrire son expérience. Ça évite les doublons et montre au citoyen qu'il n'est pas seul.
- **Suivi** de ses signalements sur l'accueil, dans un historique et sur une carte où les problèmes proches sont regroupés en bulles.
- **Noisette**, un écureuil animé qui accompagne le citoyen. Ses expressions suivent le niveau de stress déclaré, du léger malaise jusqu'à la panique, pour que la personne se sente comprise. L'échelle de stress utilise aussi des visages qui vont du jaune pâle au rouge.

### Serveur et base de données

- **API Express en TypeScript**, qui gère les comptes, la détection des zones, le choix des questions et les statistiques.
- **Vérifications faites par le serveur.** Chaque réponse est contrôlée selon sa question, la détection des zones est refaite sur le serveur, et le signalement est enregistré en une seule transaction, en entier ou pas du tout.
- **Questions du formulaire stockées dans la base**, avec des règles qui les relient aux zones et aux catégories. Le formulaire peut être modifié sans republier l'application.
- **Une ligne par réponse**, pour que les réponses soient faciles à compter dans les analyses.
- **Photos** enregistrées avec un nom aléatoire, pour qu'on ne puisse pas deviner l'adresse des photos des autres.

### Site web des urbanistes

- **Accès réservé** aux comptes urbanistes, vérifié par le serveur à chaque demande.
- **Vue d'ensemble** avec les chiffres clés (signalements, citoyens, stress moyen, part de stress élevé) et des graphiques par semaine, par niveau de stress, par catégorie et par zone.
- **Tableau des signalements**, avec les "moi aussi" regroupés sous le signalement d'origine.
- **Carte des problèmes**, où les signalements de la même catégorie à moins de 25 m forment un seul lieu.
- **Filtres** par période, catégorie, zone et statut, communs à toutes les pages.
- **Page des priorités**, qui classe les lieux selon un score sur 25.

| Facteur | Ce qu'il mesure | De 1 à 5 selon |
|---|---|---|
| Fréquence | Combien de personnes sont touchées | 1, 2, 3 à 4, 5 à 9, 10 personnes ou plus |
| Intensité | À quel point c'est stressant | Le stress moyen déclaré |
| Persistance | Depuis combien de temps le problème dure | Moins de 7 jours jusqu'à plus de 6 mois |
| Vulnérabilité | Qui fréquente ce lieu | École ou garderie (5), hôpital ou résidence pour aînés (4), transport (3), piste cyclable (2) |
| Proximité | À quelle distance se trouve un lieu sensible | Moins de 50 m (5) jusqu'à plus de 500 m (1) |

Le score classe chaque lieu en 4 niveaux (critique à partir de 20, sérieux à partir de 15, modéré à partir de 10, faible en dessous). Chaque score est expliqué en phrases, pour que l'urbaniste comprenne pourquoi un problème est prioritaire.

## 3. Évaluation

### Ce qui a été vérifié

- **Tests du parcours complet** à chaque étape, sur le simulateur iPhone et sur mon téléphone. Création de compte, signalement, "moi aussi", affichage dans l'historique, puis affichage sur le site des urbanistes.
- **Vérifications automatiques** avec TypeScript sur les trois parties du projet, avant chaque envoi sur git.
- **Vérification des calculs** du site des urbanistes, en comparant les chiffres affichés avec des requêtes faites directement dans la base.
- **Vérification des migrations**, en installant la base à partir de zéro pour confirmer qu'elle donne exactement le même formulaire que la base actuelle.
- **Contrôle des changements avec git**, pour s'assurer, par exemple, qu'un changement visuel ne touchait ni les fonctionnalités ni la base de données.

### Retours qui ont fait évoluer le projet

- **Les tests sur des cas réels** ont montré que la première version du formulaire posait des questions absurdes. Pour des toilettes dans le métro, par exemple, elle demandait le moyen de déplacement ou depuis quand le problème existait. Le formulaire a été refait pour que chaque question soit liée aux catégories où elle a du sens.
- **Les commentaires du superviseur** ont mené au facteur de vulnérabilité et à la page de signalement dynamique avec le "moi aussi".
- **Les mises en commun** ont permis de présenter l'avancement et de fixer les étapes suivantes.

### Comparaison avec une solution existante

L'application 311 Montréal permet déjà aux citoyens de signaler des problèmes urbains. CivAlert ne la remplace pas, mais ajoute ce qui lui manque pour aider à décider quoi corriger en premier.

| | 311 Montréal | CivAlert |
|---|---|---|
| Signaler un problème localisé | Oui | Oui |
| Mesurer le stress vécu par le citoyen | Non | Oui, de 1 à 5 |
| Détecter le type de lieu (école, hôpital, station) | Non | Oui, automatiquement |
| Questions adaptées au problème et au lieu | Non | Oui |
| Rejoindre un problème déjà signalé | Non | Oui, avec le "moi aussi" |
| Score de priorité expliqué pour les urbanistes | Non | Oui, sur 25 |

### Ce qui reste à valider

- **L'application n'a pas encore été testée par d'autres citoyens.** On ne sait donc pas encore si le parcours est clair pour quelqu'un qui découvre l'application.
- **Les signalements actuels sont des données de test.** Les statistiques et le score démontrent la méthode, mais ne décrivent pas encore la situation réelle à Montréal.
- **Les seuils du score** (nombre de personnes, durées, distances) sont des choix raisonnés. Ils devraient être ajustés avec des urbanistes et avec de vraies données.

### Conclusion de l'évaluation

Les tests montrent que la chaîne complète fonctionne. Un signalement fait sur le téléphone est vérifié par le serveur, enregistré avec sa zone et ses réponses, regroupé avec les signalements proches, puis classé par le score de priorité sur le site des urbanistes. La méthode est donc démontrée de bout en bout. Ce qui n'est pas encore démontré, c'est son utilité réelle, qui dépend des retours de vrais citoyens et d'urbanistes.

## 4. Bilan

### Contributions principales

- **Une méthode qui relie le stress vécu à des problèmes corrigeables**, avec des catégories concrètes adaptées à chaque type de lieu.
- **Un formulaire qui s'adapte** au lieu et au problème, géré depuis la base de données.
- **Le "moi aussi"**, qui transforme des signalements répétés en un seul problème partagé par plusieurs personnes.
- **Un score de priorité transparent**, qui combine le nombre de personnes, le stress, la durée et la vulnérabilité des personnes qui fréquentent le lieu.
- **Une plateforme complète et fonctionnelle**, avec une application mobile, un serveur et un site web pour les urbanistes.

### Objectifs

| Objectif | Statut |
|---|---|
| Collecter des signalements de stress géolocalisés | Atteint |
| Détecter automatiquement la zone autour du signalement | Atteint |
| Poser un formulaire adapté à chaque catégorie | Atteint |
| Éviter les doublons avec le "moi aussi" | Atteint |
| Donner aux urbanistes des statistiques, une carte et un score de priorité | Atteint |
| Rendre l'application testable par d'autres personnes en ligne | Non atteint |
| Valider l'application avec de vrais citoyens et des urbanistes | Non atteint |

### Forces et limites

**Forces**
- Chaque signalement relie une expérience vécue à un problème concret qu'une ville peut corriger.
- Le formulaire et le score s'adaptent au lieu, ce qui donne des données plus utiles que des questions communes à tous.
- Le score de priorité est transparent, chaque facteur est expliqué.
- Les données restent anonymes pour les autres citoyens.

**Limites**
- Le serveur et la base tournent encore sur mon ordinateur. L'hébergement sur Supabase, Render et Vercel a été étudié, mais pas mis en place.
- Les données OpenStreetMap peuvent être incomplètes ou mal étiquetées. Le choix manuel de la zone compense en partie ce problème.
- Les urbanistes ne peuvent pas encore changer le statut d'un signalement depuis le site, ni exploiter en détail les réponses du formulaire.

### Difficultés principales

- **Le passage du web au mobile**, avec les problèmes de réseau pour tester sur un vrai téléphone (connexions bloquées par le Wi-Fi, adresses IPv6), résolus temporairement avec des tunnels Cloudflare et ngrok.
- **La taille de la base** (1273 Mo), trop grosse pour un hébergement gratuit. L'analyse a montré que 920 Mo étaient des tables temporaires de l'import OpenStreetMap.
- **La conception du formulaire**, qui a demandé plusieurs versions avant de poser les bonnes questions au bon moment.

### Apprentissages

- Concevoir une base de données géographique avec PostGIS et l'utiliser pour des calculs réels (zones, distances, regroupements).
- Développer une application mobile avec React Native et Expo, et un site web avec React.
- Faire valider chaque choix par des sources ou par des tests, plutôt qu'à l'intuition.
- Travailler par petites étapes vérifiables avec git, en contrôlant ce qui change à chaque fois.


### Prochaines étapes

1. **Héberger le projet** pour qu'il soit testable avec un simple lien.
2. **Tester l'application avec plusieurs citoyens** et ajuster le parcours selon leurs retours.
3. **Permettre aux urbanistes de changer le statut** d'un signalement, pour que le citoyen sache quand son problème est réglé.
4. **Exploiter les réponses du formulaire** sur le site, par exemple le problème le plus cité pour chaque lieu.
5. **Ajuster le score de priorité** avec des urbanistes et de vraies données.