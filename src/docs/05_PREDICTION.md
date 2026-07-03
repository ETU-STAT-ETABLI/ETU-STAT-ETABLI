# 05 - PRÉDICTION

---

## 1. Objectif

Définir les règles de développement du module de classification supervisée.

Ce module répond à la quatrième question du sujet.

---

## 2. Contexte

Le sujet demande de construire un modèle capable de proposer automatiquement une orientation scolaire à partir des caractéristiques d'un élève.

Le modèle constitue une aide à la décision et ne remplace pas l'appréciation humaine.

---

## 3. Responsabilités

Le module est chargé de :

* préparer les données d'entraînement ;
* entraîner le modèle de classification ;
* effectuer les prédictions ;
* retourner les résultats à l'application.

---

## 4. Entrées

Le module reçoit :

* les données d'entraînement ;
* les caractéristiques d'un élève à prédire.

---

## 5. Sorties

Le module retourne :

* la prédiction ;
* le niveau de confiance (si disponible) ;
* les informations nécessaires à l'affichage dans l'application.

---

## 6. Contraintes

Le module doit :

* utiliser uniquement les données du projet ;
* produire des résultats reproductibles ;
* documenter les performances du modèle.

---

## 7. Hors périmètre

Le module ne réalise pas :

* la génération des données ;
* le clustering ;
* l'affichage des résultats.

---

## 8. Livrables

Le module devra fournir :

* le modèle de prédiction ;
* les fonctions de prédiction ;
* une documentation décrivant son utilisation.

---

## 9. Critères de validation

Le module sera validé si :

* il produit une prédiction ;
* la prédiction est exploitable par l'application ;
* les performances du modèle sont documentées ;
* il répond à la quatrième question du sujet.

