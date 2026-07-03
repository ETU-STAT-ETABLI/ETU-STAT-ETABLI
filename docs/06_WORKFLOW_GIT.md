# 06 - WORKFLOW GIT

---

## 1. Objectif

Définir la méthode de travail sur GitHub afin de faciliter la collaboration entre les membres du groupe.

---

## 2. Dépôt officiel

Le projet est hébergé dans un dépôt GitHub unique.

Toutes les contributions doivent passer par ce dépôt.

---

## 3. Branches

Le projet utilise les branches suivantes.

### main

Contient uniquement les versions stables du projet.

---

### develop

Contient les fonctionnalités validées en attente de livraison.

---

### feature/application

Utilisée par l'équipe Application.

---

### feature/data-science

Utilisée par l'équipe Data Science.

---

## 4. Développement

Chaque membre :

* récupère la dernière version du projet ;
* développe sa fonctionnalité ;
* teste son travail ;
* effectue un commit ;
* pousse ses modifications sur la branche correspondante.

---

## 5. Commits

Les messages de commit doivent être clairs.

Exemples :

```text
feat: ajout du module de génération des données

fix: correction du calcul de la moyenne

docs: mise à jour de la documentation

refactor: amélioration de l'organisation du code
```

---

## 6. Fusion

Une branche ne peut être fusionnée que si :

* le code compile correctement ;
* les tests sont validés ;
* la documentation est à jour ;
* le chef de projet approuve la fusion.

---

## 7. Gestion des conflits

En cas de conflit Git :

* ne pas forcer la fusion ;
* analyser le conflit ;
* demander l'avis du chef de projet si nécessaire.

---

## 8. Sauvegarde

Chaque membre doit pousser régulièrement son travail sur GitHub afin d'éviter toute perte de données.

---

## 9. Version finale

La branche **main** doit toujours contenir une version stable, fonctionnelle et documentée du projet.

Aucun développement expérimental ne doit être réalisé directement sur cette branche.

