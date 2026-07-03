# 03 - ARCHITECTURE GLOBALE

---

## 1. Objectif

Décrire l'organisation générale du projet.

Ce document ne décrit pas les algorithmes.

Il présente uniquement les responsabilités des différents modules.

---

## 2. Vue d'ensemble

Le projet est composé de deux modules principaux :

* Application
* Data Science

Ces deux modules collaborent mais restent indépendants.

---

## 3. Architecture générale

```text
                Utilisateur
                     │
                     ▼
             ┌─────────────────┐
             │   Application   │
             │      (app/)     │
             └─────────────────┘
                     │
                     ▼
             ┌─────────────────┐
             │  Data Science   │
             │      (src/)     │
             └─────────────────┘
                     │
                     ▼
                 Jeu de données
```

---

## 4. Module Application

Le dossier **app/** contient tout le code relatif à l'interface utilisateur.

Responsabilités :

* affichage des données ;
* affichage des graphiques ;
* interaction avec l'utilisateur ;
* affichage des résultats.

L'application ne réalise aucun calcul statistique.

---

## 5. Module Data Science

Le dossier **src/** contient :

* la génération des données ;
* les traitements statistiques ;
* les modèles de Machine Learning.

Aucune interface graphique ne doit être développée dans ce dossier.

---

## 6. Communication entre les modules

Le module Application communique avec le module Data Science.

Le module Data Science retourne uniquement les résultats nécessaires.

Les deux modules restent indépendants afin de faciliter les tests et la maintenance.

---

## 7. Documentation

Chaque module possède sa propre documentation.

Documentation générale :

```text
docs/
```

Documentation Data Science :

```text
src/docs/
```

---

## 8. Organisation des données

Les données sont générées par le moteur Data Science.

L'application les exploite uniquement pour :

* les afficher ;
* lancer les analyses ;
* présenter les résultats.

---

## 9. Principe d'évolution

Toute évolution de l'architecture devra être validée par le chef de projet avant son intégration dans le dépôt GitHub.

