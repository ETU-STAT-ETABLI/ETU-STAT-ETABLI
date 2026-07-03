# 04 - ORGANISATION DES ÉQUIPES

---

## 1. Objectif

Définir l'organisation du groupe, les responsabilités de chaque équipe et les règles de collaboration afin d'assurer le bon déroulement du projet.

---

## 2. Organisation générale

Le projet est organisé autour de deux équipes techniques travaillant en parallèle.

* Équipe Application
* Équipe Data Science

Les deux équipes collaborent sous la supervision du chef de projet.

---

## 3. Chef de projet

Le chef de projet est responsable de :

* l'organisation générale du projet ;
* la répartition des tâches ;
* la validation des choix techniques ;
* la gestion du dépôt GitHub ;
* la validation des fusions de code ;
* la coordination entre les équipes ;
* la validation des livrables.

---

## 4. Équipe Application

### Mission

Développer l'application utilisée par l'utilisateur.

### Responsabilités

* développer l'interface utilisateur ;
* afficher les données ;
* afficher les graphiques ;
* intégrer les modules Data Science ;
* réaliser les tests fonctionnels de l'application.

### Dossier principal

```text
app/
```

---

## 5. Équipe Data Science

### Mission

Développer le moteur d'analyse de données.

### Responsabilités

* générer les données ;
* réaliser les analyses statistiques ;
* développer les modèles de Machine Learning ;
* produire des résultats exploitables par l'application.

### Dossier principal

```text
src/
```

---

## 6. Communication entre les équipes

Les équipes travaillent de manière indépendante.

Les échanges se font uniquement par les interfaces définies dans la documentation.

Aucune équipe ne modifie directement le code de l'autre sans validation.

---

## 7. Documentation

Chaque équipe doit documenter son travail.

Toute modification importante doit être reportée dans les documents concernés.

---

## 8. Validation

Avant toute fusion dans la branche principale :

* le code doit être testé ;
* la documentation doit être à jour ;
* le chef de projet doit valider les modifications.

---

## 9. Objectif de cette organisation

Cette organisation vise à :

* faciliter le travail parallèle ;
* limiter les conflits Git ;
* simplifier l'intégration finale ;
* améliorer la qualité du projet.

