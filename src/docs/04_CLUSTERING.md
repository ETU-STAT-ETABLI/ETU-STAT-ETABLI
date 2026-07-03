# 04 - CLUSTERING

---

## 1. Objectif

Définir les règles de développement du module de classification non supervisée.

Ce module répond à la troisième question du sujet.

---

## 2. Contexte

Le sujet demande d'identifier automatiquement des groupes d'élèves présentant des caractéristiques similaires, sans connaître leur catégorie à l'avance.

L'objectif est de mettre en évidence des profils d'élèves à partir des données disponibles.

---

## 3. Responsabilités

Le module est responsable de :

* préparer les données nécessaires au clustering ;
* appliquer une méthode de classification non supervisée ;
* attribuer un cluster à chaque élève ;
* produire les visualisations permettant d'interpréter les résultats.

---

## 4. Entrées

Le module reçoit :

* le jeu de données généré ;
* les variables sélectionnées pour le clustering.

---

## 5. Sorties

Le module retourne :

* les clusters obtenus ;
* le numéro de cluster associé à chaque élève ;
* les graphiques de visualisation ;
* un résumé décrivant chaque groupe identifié.

---

## 6. Contraintes

Le module doit :

* utiliser uniquement les données générées ;
* produire des résultats reproductibles ;
* permettre l'interprétation des groupes obtenus.

---

## 7. Hors périmètre

Le module ne réalise pas :

* la génération des données ;
* les analyses statistiques descriptives ;
* la prédiction d'une orientation.

---

## 8. Livrables

À la fin du développement, le module devra fournir :

* le module de clustering ;
* les résultats du clustering ;
* les graphiques associés ;
* une documentation expliquant le fonctionnement.

---

## 9. Critères de validation

Le module sera validé si :

* chaque observation est affectée à un cluster ;
* les résultats sont cohérents ;
* les graphiques permettent d'interpréter les groupes obtenus ;
* les résultats répondent à la troisième question du sujet.

