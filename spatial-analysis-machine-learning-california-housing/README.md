# 📍 California Housing Prices — Analyse spatiale et Machine Learning

Projet académique consacré à l’analyse et à la prédiction des prix de l’immobilier
en Californie à l’aide de données géographiques et de techniques de Machine Learning.

Ce travail combine **analyse de données**, **géoinformation (SIG)** et
**apprentissage automatique** afin d’étudier l’influence de la localisation et
des variables socio-économiques sur les prix des logements.

---

## 📂 Contenu du dépôt

- 📊 **Dataset** : California Housing Prices (données du recensement américain de 1990)
- 📓 **Notebook Jupyter** :
  - Exploration et prétraitement des données
  - Analyse spatiale et visualisations
  - Modélisation par régression linéaire
  - Évaluation et interprétation des résultats
- 📄 **Rapport final (PDF)** :
  - Méthodologie
  - Résultats et analyse
  - Limites et perspectives

---

## 🎯 Objectifs du projet

- Analyser la distribution spatiale des prix de l’immobilier en Californie
- Étudier l’influence de la localisation géographique (latitude, longitude)
- Construire un modèle de Machine Learning pour la prédiction des prix
- Évaluer les performances et la capacité de généralisation du modèle
- Mettre en évidence l’apport du SIG dans l’analyse immobilière

---

## 🛠 Outils et technologies utilisés

- **Langage** : Python  
- **Environnement** : Jupyter Notebook / Visual Studio Code  
- **Bibliothèques** :
  - `pandas` — manipulation et nettoyage des données
  - `numpy` — calculs numériques
  - `matplotlib`, `seaborn` — visualisation des données
  - `scikit-learn` — modélisation et évaluation des performances

---

## 📈 Résultats principaux

- Modèle de régression linéaire avec un **coefficient de détermination R² ≈ 0,61**
- Influence marquée de :
  - le **revenu médian**
  - la **localisation géographique**
- Séparation spatiale claire entre :
  - zones côtières et urbaines (prix élevés)
  - zones intérieures et rurales (prix plus abordables)

---

## ⚠ Limites du projet

- Dataset basé sur des données historiques (année 1990)
- Absence de certaines variables importantes :
  - état des logements
  - infrastructures et services de proximité
  - indicateurs de sécurité
- Le modèle linéaire ne capture pas entièrement la complexité et la non-linéarité
  du marché immobilier

---

## 💡 Perspectives d’amélioration

- Utilisation de modèles non linéaires :
  - forêts aléatoires (Random Forest)
  - méthodes de gradient boosting
- Ajout de variables spatiales (distance à la côte, densité urbaine)
- Validation croisée pour une évaluation plus robuste
- Développement d’outils interactifs (tableau de bord ou API de prédiction)

---

## 🎓 Contexte académique

Ce projet a été réalisé dans le cadre d’un **cycle ingénieur en Géoinformation (SIG)**,
au sein du module **Algorithmique et Programmation Python**.

---

📌 *Ce dépôt est destiné à des fins pédagogiques et de recherche.*
