# Fiche sujet — Appli web pour troupes d’improvisation théâtrale

> Version du 13/12/2026  · Auteur : CRÉTÉ Romain · Statut : validée et verrouillée

## 1. Idées comparées

**Critères :**
* Idée A : appli web pour deux troupes d'improvisation théâtrale (*Les Toiles Filantes* & *Les Toussapourça*)
* Idée B : appli web pour une maison d'assistantes maternelles
* Idée C : appli web gestion stock denrées et proposition repas

**Public réel :**
* A : oui, deux vraies troupes (*Les Toiles Filantes* et *Les Toussapourça* issue des ateliers amateurs)
* B : oui, MAM qui existe vraiment à Saint-Péravy-la-Colombe
* C : non, idée de sujet née d'une observation personnelle

**Rôles (au moins deux) :**
* A : 4 profils cloisonnés : Visiteur (public), Joueur (via lien WhatsApp dédié sans compte), Coordinateur (catégories & projection en salle) et Administrateur (gestion du site).
* B : 2 ou + : membre de la MAM, parent (ou visiteur)
* C : 2 ou + : gestionnaire du stock, membre du foyer

**Entités liées (4 à 6), qui vivent dans le temps :**
* A : Troupe, spectacle, présence/sondage joueur, carte de catégorie, historique d'utilisation (date, étoiles multi-coordinateurs, commentaire), avis public.
* B : Profil utilisateur, fiche d'activités, suivi quotidien de l'enfant, contrat type.
* C : Profil utilisateur, stockage denrée, type de denrée, carte proposition de repas.

**Règles métier :**
* A : modération obligatoire des avis publics avant affichage, unicité et verrouillage des votes joueurs (anti-double vote / anti-usurpation), cloisonnement strict des 4 espaces par rôle, notation multi-coordinateurs avec calcul de moyenne et repère visuel UI, cohérence des données de projection en salle.
* B : nombre d'heures à ne pas dépasser par semaine, les frais d'entretien s'appliquent uniquement selon les jours de garde effectifs.
* C : message d'alerte quand il ne reste plus qu'un seul produit du stock.

**Usage sur téléphone :**
* A : consultation et coche rapide des présences/sondages par les joueurs via le lien partagé sur WhatsApp, saisie rapide des étoiles et commentaires facultatifs après un spectacle par les coordinateurs, consultation de l'agenda et lien vers la billetterie externe côté public.
* B : gestion des rendez-vous et simulation rapide des tarifs/heures lors des entretiens avec les parents.
* C : gérer ses stocks et son organisation depuis son portable.

**Place pour MongoDB :**
* A : mémorisation des avis spectateurs modérés, de l'historique détaillé des passages de thèmes (date, spectacle, notes multi-coordinateurs en étoiles, commentaires optionnels) et des retours post-spectacle à structure souple.
* B : historique et suivi des activités de l'enfant
* C : mémorisation des différents types de repas de la semaine avec système de notation et proposition des repas les mieux notés lors de la génération

**Tenable (MVP de 5 à 7 user stories *Must*) :**
* A : oui, vitrine des deux troupes + agenda avec billetterie externe .
* B : oui, version centrée sur la vitrine de la MAM et la présentation des membres/places disponibles.
* C : oui, version centrée sur la gestion de stock sans la génération de proposition de repas.

**Mon intérêt pour le sujet :**
* A : fort (réel besoin métier, activité théâtrale pratiquée)
* B : moyen, risque de données sensibles concernant un mineur
* C : faible, pas de logique métier

**Décision :**
* A : retenue
* B : écartée
* C : écartée

## 2. Le problème

- Site web inexistant pour les deux troupes (*Les Toiles Filantes* et *Les Toussapourça*), qui communiquent uniquement via les réseaux sociaux.
- Dispersion des informations internes et des disponibilités/sondages des joueurs dans les fils de discussion WhatsApp.
- Absence de suivi structuré des cartes de catégories jouées (compteur, appréciation multi-coordinateurs, commentaires, date) et besoin d'une page d'affichage numérique projetable pour les matchs des *Toussapourça*.

## 3. Les 4 espaces et le cloisonnement des rôles

### Les 4 espaces de l'application
1. **La Vitrine :** présentation des deux troupes, agenda des prochains spectacles (lien billetterie externe), lien `coach1pro.com`, réseaux sociaux et dépôt/affichage des commentaires publics validés par l'administrateur.
2. **Le Sondage d'organisation :** page directe et fermée (accessible uniquement via lien partagé sur WhatsApp, sans menu) où les joueurs cochent leurs disponibilités/présences et répondent aux sondages.
3. **La Gestion des catégories :** espace privé des coordinateurs pour consulter, créer, modifier, noter (1 à 5 étoiles), commenter et suivre l'utilisation des cartes, avec un code couleur automatique selon leur popularité et leur fréquence.
4. **La Projection en salle :** écran d'affichage et de contrôle en direct pour les coordinateurs lors des matchs (scores, thème/catégorie en cours et chronomètre).

### Qui accède à quoi (Rôles et navigation)

| Rôle | Accès et navigation | Ce qu'il fait | Ce qu'il n'a pas le droit de faire |
|---|---|---|---|
| **Public (Visiteur)** | Uniquement **La Vitrine** (aucun lien vers le reste). | Consulte les informations troupes, l'agenda (avec lien billetterie externe), le lien `coach1pro.com`, les réseaux sociaux et dépose un avis. | Accéder à l'espace privé des joueurs, modérer les avis, gérer les cartes de thèmes ou accéder à la projection en salle. |
| **Joueur** | Uniquement **Le Sondage d'organisation** (page fermée sans menu via lien WhatsApp). | Accède sans compte via un lien dédié partagé sur WhatsApp et coche sa présence / ses disponibilités. | Voter deux fois, modifier le vote d'un autre joueur, naviguer vers d'autres pages, modifier les événements ou gérer les cartes/avis. |
| **Coordinateur** | Navigue uniquement entre **La Gestion des catégories** et **La Projection en salle**. | Se connecte pour consulter, créer/modifier les cartes de catégories, les noter (1 à 5 étoiles), ajouter un commentaire facultatif et piloter en direct la page affichée pour les matchs (score, thème, chrono). | Gérer l'administration du site (événements, liens billetterie, sondages, modération des avis publics, gestion des comptes) ou contourner les règles métier. |
| **Administrateur** | Accès à **l'administration globale du site** (gestion Vitrine, modération avis, sondages, comptes). | Se connecte de manière sécurisée pour gérer les événements et contenus de la Vitrine, modérer/valider les avis publics, créer et partager les sondages/liens joueurs sur WhatsApp et gérer les comptes/droits. | Intervenir sur la Projection en salle ou la Gestion des catégories (réservées aux Coordinateurs), ni contourner les règles métier de validation. |

## 4. Fonctionnalités principales

- **Vitrine & visibilité :** renseigner le visiteur sur les deux troupes (*Les Toiles Filantes* et *Les Toussapourça* avec lien vers `coach1pro.com`) et les prochains spectacles (avec lien vers la billetterie externe).
- **Avis spectateurs modérés :** permettre au public de déposer un avis sans compte, publié uniquement après validation explicite par un administrateur.
- **Sondage d'organisation & présences (Joueurs) :** centraliser les informations internes des prochains spectacles et permettre aux joueurs de cocher leur présence ou répondre aux sondages sur mobile via un lien fermé partagé sur WhatsApp (avec verrouillage anti-double vote et anti-usurpation).
- **Gestion des catégories & retours :** gérer le répertoire des cartes catégories  avec compteur d'utilisation, notation post-spectacle en étoiles (1 à 5) datée, commentaire optionnel sous la carte (saisie multi-coordinateurs) et code couleur automatique non bloquant selon la popularité et la fréquence.
- **Projection en salle (*Les Toussapourça*) :** afficher et piloter une page dédiée en direct sur projecteur pour les matchs de la troupe amateur (score, chronomètre, catégorie, thème).

## 5. Données principales et règles métier

### Entités principales
- **Troupe :** identifie *Les Toiles Filantes* (formats longs) ou *Les Toussapourça* (troupe issue des ateliers amateurs) et rattache les spectacles et historiques associés.
- **Spectacle :** date, horaire, lieu, lien vers la billetterie externe, consignes internes (dress code, informations pratiques) et statut (à venir ou passé). Il est rattaché à une **Troupe** et accueille les **Présences / Sondages joueurs**.
- **Joueur (participation) :** enregistre la disponibilité ou la réponse au sondage d'un membre de troupe pour un **Spectacle** ou événement ouvert via l'espace dédié accessible par lien WhatsApp.
- **Carte de catégorie :** paramètres de la carte, compteur d'utilisation, moyenne d'étoiles calculée et indicateur visuel de popularité (code couleur).
- **Historique d'utilisation :** trace chaque passage d'une **Carte de catégorie** lors d'un spectacle avec la date, les notes de 1 à 5 étoiles et les commentaires optionnels des coordinateurs.
- **Avis spectateur :** commentaire déposé librement par le public, associé à un statut de modération (`en attente`, `validé`, `refusé`).
- **Administrateur :** compte authentifié permettant de gérer les contenus de la Vitrine, modérer les avis, créer les sondages/liens joueurs et gérer les comptes.
- **Coordinateur :** compte authentifié permettant exclusivement de gérer/noter les catégories et de piloter l'écran de projection en salle.

### Stockage
- **Base relationnelle (MySQL) :** les entités structurées et fixes (`Troupe`, `Spectacle`, `Format`, `CarteCategorie`, `ParticipationJoueur`, `Administrateur`, `Coordinateur`) qui demandent des relations strictes, un contrôle d'unicité des votes et une intégrité référentielle.
- **Base NoSQL (MongoDB) :**
  - Les **Avis spectateurs** modérés (contenu libre, statut de validation, métadonnées).
  - L'**Historique détaillé des utilisations de thèmes** (date, spectacle, notes multi-coordinateurs en étoiles, commentaires optionnels) et les retours post-spectacle à structure souple.
- **Pourquoi MongoDB ?** Les retours d'expérience après spectacle, l'historique évolutif des passages de thèmes (avec plusieurs notes et commentaires par représentation) et les avis publics ont une structure souple qui varie selon les représentations. Le format document (JSON) de MongoDB permet de stocker ces données évolutives sans figer le schéma relationnel.

### Règles métier verrouillées
1. **Modération obligatoire des avis :** tout avis envoyé par le public passe en statut `en attente` et reste masqué par défaut jusqu'à validation explicite par un administrateur.
2. **Notation, commentaire et historique des cartes de catégories :** chaque utilisation enregistrée d'un thème crée une entrée datée avec une note de 1 à 5 étoiles et un commentaire optionnel (saisis uniquement par les coordinateurs), incrémente le compteur d'utilisation et recalcule la moyenne d'étoiles de la carte.
3. **Calcul d'indicateur visuel de popularité (UI) :** un repère coloré positif et non bloquant est attribué automatiquement côté interface selon le croisement entre le nombre d'utilisations et la moyenne d'étoiles : gris (0 utilisation / jamais joué), vert (joué 1 fois), puis évolution progressive vers bleu, violet et orange selon la fréquence et la moyenne d'étoiles.
4. **Unicité et verrouillage des choix des joueurs :** un joueur accède à la page fermée via le lien partagé sur WhatsApp et ne peut cocher ou modifier son choix que sur le sondage en cours ou sa présence au prochain spectacle. Le système empêche tout double vote et bloque toute modification ou usurpation du vote d'un autre joueur.
5. **Cloisonnement strict des espaces et des droits :** Visiteur = Vitrine uniquement ; Joueur = page Sondage fermée sans menu ; Coordinateur = Gestion des catégories + Projection en salle uniquement ; Admin = gestion du site (Vitrine, modération avis, sondages, comptes). Aucun rôle ne peut contourner les règles de validation métier.
6. **Cohérence de la projection en salle :** les scores et le chronomètre affichés en direct pour *Les Toussapourça* doivent toujours être supérieurs ou égaux à zéro et reliés à une catégorie et un thème valides.

## 6. Couverture des compétences CP2 à CP9

| Compétence | Où elle s'exercera dans mon projet |
|---|---|
| CP2 Interfaces : web (étape 2) et mobile (étape 4) | Site vitrine des deux troupes, espace mobile fermé de coche des présences/sondages via lien WhatsApp, interface admin et écran de projection en salle. |
| CP3 Composants métier : domaine métier testé (étape 4) | Calcul de l'indicateur de popularité des thèmes (compteur + moyenne d'étoiles), règles de modération des avis, verrouillage d'unicité des votes joueurs et contrôle de l'écran de match. |
| CP4 Gestion de projet : (étapes 1 et 3) | Découpage du projet en périmètre MVP et version complète, planification des tâches et suivi du versionnement sur GitHub. |
| CP5 Besoins et maquettes (étapes 2 et 5) | Recueil des besoins auprès des deux troupes, définition des règles métier et création des maquettes (wireframes) pour les 4 espaces. |
| CP6 Architecture en couches (étape 6) | Interface public/utilisateur (Front-end), logique métier/API (Back-end) et base de données (Persistance). |
| CP7 Base relationnelle (étape 7) | Création de la base MySQL. |
| CP8 Accès SQL et NoSQL avec MongoDB (étapes 3 et 8) | Requêtes SQL vers MySQL et stockage MongoDB pour les avis modérés et l'historique étoilé/commenté des thèmes. |
| CP9 Tests (étape 9) | Affichage et navigation : rendu correct du site, navigation entre les pages (cloisonnement des 4 espaces selon le rôle) et comportement responsive vérifiés ; Liens externes et partage : réseaux sociaux, liens vers d'autres sites et liens destinés à WhatsApp testés ; Spectacles et avis publics : affichage à jour des dates de spectacles et publication des commentaires visiteurs uniquement après validation de l'administrateur ; Joueurs et sondages : enregistrement fiable des présences et réponses aux sondages, et blocage de la double réponse ou de l'usurpation d'un autre joueur ; Authentification et sécurité : connexion des profils Admin et Coordinateur et contrôle de la sécurité des mots de passe à la création ; Cartes de catégories : affichage, création, modification, notation, commentaire et rendu automatique des codes couleur ; Écran de match : affichage vérifié (y compris sur projecteur) pour le chrono, la catégorie et le thème. |

## 7. Objectifs et limites (expression des besoins)

### Objectifs
- Un visiteur peut connaître en quelques secondes la date et le lieu de la prochaine représentation des deux troupes et accéder directement à la billetterie externe.
- Un visiteur peut déposer un avis sur un spectacle sans créer de compte.
- Un joueur peut accéder via un lien dédié partagé sur WhatsApp à une page fermée pour consulter les informations pratiques des prochains spectacles et cocher sa présence ou répondre au sondage sur mobile sans compte (sans pouvoir voter deux fois ni modifier le choix d'un autre joueur).
- Un coordinateur peut suivre l'historique des thèmes joués grâce au compteur d'utilisation, à la notation en étoiles (1 à 5), aux commentaires et à l'indicateur coloré de popularité, et piloter l'écran de projection en salle pour *Les Toussapourça*.
- L'administrateur peut gérer l'ensemble des contenus de la Vitrine, modérer les avis publics et créer/partager les sondages joueurs.

### Limites
- Pas de gestion d'un système de billetterie ni de paiement en ligne (lien vers la billetterie externe uniquement).
- Pas de création de compte pour le public ni pour les joueurs.
- Pas de gestion de données sensibles (mineurs, données médicales ou financières).

### Contraintes
- Projet développé par un seul développeur.
- Respect du périmètre technique imposé par la formation CDA : utilisation de MySQL et MongoDB.

## 8. Utilisateurs à interroger et questions ouvertes

### Utilisateurs à interroger
- **Les responsables des troupes *Les Toiles Filantes* et *Les Toussapourça* :** pour valider les informations à afficher côté public, les règles de modération et l'écran de projection en salle.
- **Les membres des deux troupes :** pour recueillir leurs attentes sur la page mobile de coche des présences/sondages via lien WhatsApp et le suivi des thèmes.

### Questions ouvertes
- **Seuils de l'indicateur coloré :** quels seuils exacts de nombre de passages et de moyenne d'étoiles déclenchent le passage de vert à bleu, violet et orange ?
- **Gestion du lien joueur :** faut-il prévoir un bouton permettant à l'administrateur de régénérer le lien secret en cas de besoin tout en facilitant sa copie vers WhatsApp ?
- **Affichage de l'écran de match :** quelles informations exactes doivent apparaître sur la page projetée lors d'un match des *Toussapourça* (noms des équipes, score, chrono, catégorie, thème) ?
