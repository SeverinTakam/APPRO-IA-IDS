# Détection d'Attaques Applicatives Basée sur l'IA

## Description
Ce projet explore l'utilisation de l'intelligence artificielle pour la détection des attaques applicatives, en particulier les attaques par injection SQL. Il met en œuvre différents modèles d'apprentissage automatique et évalue leur performance sur des jeux de données pertinents.

## Sujet
Le but de ce projet est de découvrir les approches basées sur l'IA pour la détection d’intrusion (ou d’attaques). Le but est de créer une expérience (sous forme de notebook ou de code dans un dépôt). En particulier, nous nous intéressons au cas des IDS applicatifs et à la détection d’attaques sur les bases de données. Nous souhaitons aussi étudier la robustesse de ces mécanismes contre les méthodes d’évasions. L’expérience créée devra permettre d’analyser les performances de différents modèles mais aussi de changer le dataset pris comme source d’information pour l’entraînement puis le test de modèles de détection.

## Structure du Projet

- **Notebooks**
  - `MLsqlSAA.ipynb`: Contient l'implémentation principale du projet, incluant le prétraitement des données, la construction des modèles, l'entraînement et l'évaluation.

- **Données**
  - Le projet utilise des datasets pour les attaques SQLi disponibles sur Kaggle et dans des publications scientifiques. Voir les sections "Sources de données" ci-dessous pour plus de détails.

## Prérequis

Assurez-vous d'avoir installé les librairies suivantes avant d'exécuter le notebook :
- `nltk`
- `pandas`
- `numpy`
- `tensorflow`
- `keras`
- `scikit-learn`
- `scikeras`

Vous pouvez installer les dépendances en utilisant pip :
```bash
pip install nltk pandas numpy tensorflow keras scikit-learn scikeras

pour Waf-a-mole  n'oublier pas d'exécuter: pip install -r requirements.txt