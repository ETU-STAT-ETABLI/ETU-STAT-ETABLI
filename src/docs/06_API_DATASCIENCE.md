# 06 - API DATA SCIENCE

---

## 1. Objectif

Définir le contrat d'échange entre le moteur Data Science et l'application.

Ce document constitue la référence officielle concernant les interfaces entre les deux équipes.

---

## 2. Contexte

L'équipe Application et l'équipe Data Science développent leurs modules de manière indépendante.

Pour permettre leur intégration, les échanges doivent respecter des interfaces clairement définies.

---

## 3. Responsabilités

### Équipe Data Science

Elle fournit des fonctions permettant :

* de générer les données ;
* d'effectuer les analyses statistiques ;
* de calculer les corrélations ;
* d'exécuter le clustering ;
* d'effectuer les prédictions.

---

### Équipe Application

Elle consomme ces fonctions afin de :

* afficher les données ;
* afficher les résultats ;
* présenter les graphiques ;
* permettre l'interaction avec l'utilisateur.

---

## 4. Principe de communication

L'application ne réalise aucun calcul statistique.

Toutes les opérations d'analyse sont exécutées par le moteur Data Science.

L'application se contente d'appeler les fonctions mises à disposition.

---

## 5. Contrat des interfaces

Chaque fonction exposée par le moteur devra préciser :

* son nom ;
* son objectif ;
* ses paramètres d'entrée ;
* sa valeur de retour ;
* les éventuelles erreurs possibles.

---

## 6. Évolution

Toute modification d'une interface publique devra être documentée avant son intégration.

Les modifications incompatibles devront être validées par le chef de projet.

---

## 7. Documentation

Chaque fonction publique devra être documentée afin de permettre son utilisation par l'équipe Application.

---

## 8. Tests d'intégration

Avant toute fusion :

* les fonctions devront être testées ;
* l'application devra pouvoir les utiliser sans modification du moteur Data Science.

---

## 9. Critères de validation

Cette API sera considérée comme validée si :

* toutes les fonctions nécessaires sont disponibles ;
* les interfaces sont documentées ;
* les deux équipes peuvent travailler indépendamment ;
* l'intégration finale s'effectue sans modification majeure des modules.

