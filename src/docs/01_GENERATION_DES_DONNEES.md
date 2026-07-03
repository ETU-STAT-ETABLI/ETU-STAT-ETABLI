# 01 - GÉNÉRATION DES DONNÉES

---

## 1. Objectif

Ce document décrit les règles permettant de générer le jeu de données utilisé par le projet.

Il constitue la référence officielle pour toute la partie génération des données.

---

## 2. Contexte

Le sujet du TP impose que le jeu de données soit généré automatiquement à partir du nom du chef de groupe.

La génération doit être reproductible afin que deux exécutions produisent exactement les mêmes résultats lorsque les mêmes paramètres sont utilisés.

---

## 3. Responsabilités

Le module de génération est responsable de :

* transformer le nom du chef de groupe en graine numérique ;
* initialiser le générateur aléatoire ;
* produire les observations ;
* enregistrer le jeu de données.

---

## 4. Entrées

Le module reçoit :

* le nom complet du chef de groupe.

---

## 5. Sorties

Le module produit :

* un jeu de données structuré ;
* un fichier CSV contenant toutes les observations.

---

## 6. Contraintes

Le module doit :

* respecter les règles du sujet ;
* produire des données cohérentes ;
* garantir la reproductibilité ;
* ne contenir aucun traitement statistique.

---

## 7. Hors périmètre

Le module ne réalise pas :

* d'analyse statistique ;
* de visualisation ;
* de prédiction ;
* de clustering.

---

## 8. Livrables

À la fin du développement, le module devra fournir :

* le générateur de données ;
* le fichier CSV généré ;
* la documentation du fonctionnement.

---

## 9. Critères de validation

Le module est validé si :

* les données sont générées correctement ;
* les données sont reproductibles ;
* le fichier produit est exploitable par les autres modules.

