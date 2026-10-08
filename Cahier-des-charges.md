# Cahier des charges — BodyTrack

## 1. Contexte et définition du problème

Les personnes débutant la musculation au poids du corps peuvent rencontrer plusieurs difficultés lorsqu'elles s'entraînent seules. Elles peuvent notamment avoir du mal à choisir leurs exercices, à organiser leurs séances ou à vérifier si leurs mouvements sont correctement réalisés.

**BodyTrack** est un projet d'application destiné principalement aux personnes débutantes souhaitant pratiquer la musculation au poids du corps.

L'application aura pour objectif d'accompagner l'utilisateur pendant ses séances, de lui fournir un retour sur l'exécution de certains mouvements et de lui permettre de suivre sa progression.

La problématique principale du projet est donc :

> **Comment aider une personne débutante à réaliser correctement des exercices de musculation au poids du corps et à suivre sa progression grâce à une application capable d'analyser ses mouvements ?**

Dans un premier temps, le projet se concentrera sur l'analyse du **squat à l'aide d'une caméra Kinect**.

---

## 2. Objectif du projet

L'objectif principal est de développer une application de musculation au poids du corps permettant à l'utilisateur de :

- créer et gérer son profil ;
- consulter les exercices disponibles ;
- créer ou suivre une séance ;
- réaliser des exercices ;
- analyser l'exécution du squat grâce à une caméra Kinect ;
- recevoir un retour sur son mouvement ;
- enregistrer ses résultats ;
- consulter son historique et sa progression.

Le développement sera réalisé progressivement afin d'obtenir en priorité un **MVP fonctionnel** centré sur le squat et l'analyse du mouvement.

Si le temps disponible le permet, d'autres exercices au poids du corps pourront être ajoutés.

---

## 3. Périmètre et limites

### 3.1. Périmètre

Le projet comprend :

- une application mobile ;
- un système de gestion des utilisateurs ;
- la gestion des séances ;
- la gestion des exercices ;
- un historique des performances ;
- un backend avec une API REST ;
- une base de données ;
- l'utilisation d'une caméra Kinect ;
- le suivi des articulations nécessaires à l'analyse du squat ;
- l'analyse de certains paramètres du mouvement ;
- un retour à l'utilisateur.

### 3.2. Limites

Le premier objectif sera de rendre fonctionnelle l'analyse du **squat**.

Les autres exercices ne sont pas indispensables à la réussite du projet et pourront être ajoutés comme extensions si le temps disponible le permet.

Le projet ne vise pas à remplacer un coach sportif ou un professionnel de santé. L'analyse réalisée par l'application constitue une aide au suivi de l'exécution des exercices et ne garantit pas une évaluation parfaite de la technique.

Le projet devra rester réalisable dans le temps disponible pour le TFE.

---

## 4. Fonctionnalités attendues

### 4.1. Gestion du compte

L'utilisateur pourra :

- créer un compte ;
- se connecter ;
- se déconnecter ;
- consulter son profil ;
- modifier certaines informations de son profil.

### 4.2. Gestion des exercices

L'utilisateur pourra :

- consulter les exercices disponibles ;
- consulter les informations d'un exercice ;
- consulter les consignes d'exécution ;
- connaître le nombre de séries et de répétitions prévues.

### 4.3. Gestion des séances

L'utilisateur pourra :

- créer une séance ;
- sélectionner des exercices ;
- démarrer une séance ;
- suivre les exercices prévus ;
- terminer une séance ;
- enregistrer les résultats de la séance.

### 4.4. Analyse du squat avec la Kinect

Le système devra pouvoir :

- détecter la Kinect ;
- récupérer les données nécessaires au suivi du corps ;
- identifier les principales articulations nécessaires à l'analyse ;
- suivre les mouvements de l'utilisateur ;
- calculer certains angles ou paramètres du mouvement ;
- détecter les répétitions ;
- analyser certains critères du squat ;
- fournir un retour à l'utilisateur.

Exemple de retour :

```text
Position correcte
Amplitude suffisante
Répétition validée
```

Les critères précis qui seront analysés seront définis durant la phase de recherche et de prototypage.

### 4.5. Suivi de progression

L'utilisateur pourra :

* enregistrer ses séances ;
* consulter son historique ;
* consulter ses résultats ;
* visualiser son évolution.

### 4.6. API REST

Le backend fournira une API REST permettant à l'application de communiquer avec les données du système.

## 5. Contraintes

### 5.1 Contraintes techniques

- L’application mobile doit communiquer avec un backend via une API REST.
- Une base de données doit permettre de stocker les informations des utilisateurs, des séances et des résultats.
- Le système doit intégrer une caméra Kinect pour l’analyse des mouvements.
- Les données de suivi corporel fournies par la Kinect doivent être exploitables pour analyser les mouvements.
- Les données personnelles des utilisateurs doivent être protégées.
- Les communications avec le serveur devront être sécurisées lors du déploiement.
- L’application doit rester utilisable sur un appareil mobile.

### 5.2 Contraintes liées au TFE

- Le projet doit rester réalisable dans le temps disponible pour le TFE.
- L’analyse du squat constitue la fonctionnalité principale.
- Les autres exercices seront ajoutés uniquement si le temps restant le permet.
- Le développement sera réalisé progressivement.
- Un MVP devra être fonctionnel avant l’ajout de fonctionnalités supplémentaires.
- Les fonctionnalités seront priorisées selon leur importance et leur complexité.

### 5.3 Contraintes liées à la Kinect

- La qualité de l’analyse dépend de la position de la caméra.
- Le corps de l’utilisateur doit être suffisamment visible par la Kinect.
- La distance entre l’utilisateur et la caméra peut influencer la qualité du suivi.
- Les limitations techniques de la Kinect peuvent avoir un impact sur la précision de l’analyse.

---

## 6. Données, stockage et intégrations

### 6.1 Données utilisateur

Les informations suivantes pourront être enregistrées :

- Nom
- Prénom
- Adresse e-mail
- Mot de passe
- Niveau de l’utilisateur
- Informations nécessaires à la personnalisation de l’expérience

### 6.2 Données des séances

Pour chaque séance, le système pourra enregistrer :

- Date de la séance
- Exercices réalisés
- Nombre de séries
- Nombre de répétitions
- Durée de la séance
- Résultats de l’analyse
- Informations liées aux performances

### 6.3 Données d’analyse

L’analyse du squat pourra utiliser :

- La position des articulations détectées.
- Les angles des articulations.
- Les différentes phases du mouvement.
- Le nombre de répétitions détectées.
- Les résultats de l’analyse.
- Les éventuelles erreurs détectées dans le mouvement.

Les données réellement enregistrées seront définies en fonction des besoins du projet.

### 6.4 Stockage

Une base de données relationnelle, telle que **PostgreSQL**, pourra être utilisée pour stocker les données de l’application.

### 6.5 Intégrations

Le projet devra permettre la communication entre :

- L’application mobile.
- Le backend REST.
- La base de données.
- La Kinect.
- La documentation de l’API avec Swagger/OpenAPI.

### 6.6 Architecture générale

```text
Application mobile
        │
        │ HTTPS / REST
        ▼
Backend REST API
        │
        ▼
Base de données

Kinect
   │
   ▼
Analyse des mouvements
   │
   ▼
Retour à l'utilisateur
```

## 7. Livrables et échéances

### 7.1 Livrables prévus

Les principaux livrables du projet seront :

- Cahier des charges.
- Maquettes de l’application.
- Application mobile fonctionnelle.
- Backend REST.
- Base de données.
- Documentation de l’API.
- Système d’analyse du squat avec la Kinect.
- Tests de l’application et du backend.
- Documentation technique.
- Documentation utilisateur.
- Présentation finale du projet.

### 7.2 Étapes de développement

1. Analyse des besoins.
2. Conception de l’application.
3. Développement du MVP.
4. Développement du backend.
5. Gestion des séances et de l’historique.
6. Intégration de la Kinect.
7. Développement de l’analyse du squat.
8. Tests et corrections.
9. Finalisation et documentation.

### 7.3 Échéances

Les dates précises seront définies en fonction du calendrier officiel du TFE.

Le développement sera réalisé progressivement afin d’obtenir une première version fonctionnelle le plus tôt possible et de conserver suffisamment de temps pour les tests et les améliorations.

---

## 8. Critères de validation et d’acceptation

### 8.1 Application mobile

L’application sera considérée comme fonctionnelle si l’utilisateur peut :

- Créer un compte.
- Se connecter.
- Consulter et modifier son profil.
- Consulter les exercices disponibles.
- Créer une séance.
- Réaliser une séance.
- Enregistrer les résultats.
- Consulter son historique.

### 8.2 Kinect et analyse du squat

Le système devra être capable de :

- Détecter la Kinect.
- Récupérer les données de suivi corporel.
- Suivre les articulations nécessaires à l’analyse.
- Détecter les différentes phases du mouvement.
- Détecter les répétitions.
- Évaluer certains critères du squat.
- Fournir un retour compréhensible à l’utilisateur.

### 8.3 Backend

Le backend devra :

- Permettre la communication avec l’application mobile.
- Enregistrer les données dans la base de données.
- Fournir les principales routes de l’API.
- Être documenté avec Swagger/OpenAPI.
- Séparer les données des différents utilisateurs.
- Protéger les informations sensibles.

### 8.4 Qualité générale

Le projet devra également :

- Gérer les erreurs principales.
- Proposer une interface compréhensible.
- Être suffisamment simple à utiliser pour un débutant.
- Posséder une documentation technique.
- Contenir des tests permettant de vérifier les principales fonctionnalités.

---

## 9. Ressources et responsabilités

### 9.1 Matériel

Le projet pourra nécessiter :

- Un ordinateur de développement.
- Un smartphone pour tester l’application.
- Une caméra Kinect.
- Éventuellement un Raspberry Pi dans le cadre d’une évolution future.

### 9.2 Logiciels et outils

Les outils envisagés sont :

- Visual Studio Code
- Git
- GitHub
- GitHub Projects
- GitHub Wiki
- Figma
- React Native
- TypeScript
- Node.js
- PostgreSQL
- Swagger/OpenAPI

La technologie utilisée pour l’intégration de la Kinect sera définie après les recherches et les premiers prototypes.

### 9.3 Responsabilités de l’étudiant

L’étudiant sera responsable de :

- L’analyse des besoins.
- La conception de l’application.
- La création des maquettes.
- Le développement de l’application mobile.
- Le développement du backend.
- La conception de la base de données.
- L’intégration de la Kinect.
- Le développement de l’analyse des mouvements.
- La réalisation des tests.
- La documentation du projet.
- Le suivi de l’avancement.
- La préparation de la présentation finale.

### 9.4 Responsabilités du promoteur / rapporteur

Le promoteur ou rapporteur pourra :

- Suivre l’avancement du projet.
- Donner des recommandations.
- Valider les grandes orientations du projet.
- Aider à maintenir un périmètre réaliste.
- Fournir des retours sur les différentes étapes du projet.