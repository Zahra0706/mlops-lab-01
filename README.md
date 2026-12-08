# MLOps Lab 01 – From Notebook to Production-Ready Mini-System

## Présentation

Ce projet consiste à transformer un workflow classique de Machine Learning en un mini-système MLOps structuré et automatisé, autour de la prédiction du churn client.

Il couvre les principales étapes du cycle de vie d'un modèle ML : préparation des données, entraînement, validation, versionnement, déploiement et monitoring.

## Objectifs

- Préparer et contrôler la qualité des données.
- Entraîner et évaluer un modèle de Machine Learning.
- Versionner et enregistrer les modèles dans une Model Registry.
- Appliquer un Quality Gate avant la promotion d'un modèle.
- Développer une API REST avec FastAPI pour les prédictions.
- Journaliser les prédictions et mesurer leur latence.
- Détecter la dérive des données (Data Drift).
- Gérer les versions des modèles et effectuer un rollback.

## Technologies utilisées

- **Python**
- **Pandas & NumPy**
- **Scikit-learn**
- **FastAPI**
- **Uvicorn**
- **Joblib**
- **Git & GitHub**

## Structure du projet

```text
mlops-lab-01/
│
├── data/
│   ├── raw.csv
│   └── processed.csv
│
├── logs/
│   └── predictions.log
│
├── models/
│   └── model.joblib
│
├── registry/
│   ├── current_model.txt
│   ├── metadata.json
│   ├── current_model.json
│   └── train_stats.json
│
├── src/
│   ├── generate_data.py
│   ├── prepare_data.py
│   ├── train.py
│   ├── register.py
│   ├── api.py
│   ├── monitor_drift.py
│   └── rollback.py
│
├── requirements.txt
└── README.md
```

## Installation

Cloner le projet :

```bash
git clone <repository-url>
cd mlops-lab-01
```

Créer un environnement virtuel :

```bash
python -m venv venv
```

Activer l'environnement :

```powershell
.\venv\Scripts\Activate.ps1
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

## Exécution

1. Générer le dataset.
2. Préparer les données et effectuer les contrôles qualité.
3. Entraîner et évaluer le modèle.
4. Enregistrer le modèle et appliquer le Quality Gate.
5. Lancer l'API FastAPI :

```bash
uvicorn src.api:app --reload
```

6. Accéder à la documentation interactive :

```text
http://127.0.0.1:8000/docs
```

## Fonctionnalités principales

| Module | Description |
|---|---|
| Data Preparation | Nettoyage et validation des données |
| Model Training | Entraînement et évaluation |
| Model Registry | Versionnement des modèles |
| Quality Gate | Validation avant promotion |
| Prediction API | Prédiction via FastAPI |
| Monitoring | Détection du Data Drift |
| Rollback | Restauration d'un modèle accepté |

## Projet académique

Projet réalisé dans le cadre de la formation en ingénierie informatique, spécialité Big Data.

## CI/CD Workflow – GitHub Actions

This project includes an automated CI/CD pipeline using GitHub Actions.

The workflow supports GitFlow branches and performs the following jobs:

- **CI:** Checks the project and its dependencies.
- **ML Validation:** Validates the Machine Learning model.
- **CD:** Simulates the delivery process on the main branch after successful validation.

The pipeline is designed to automate quality checks and ensure reliable model delivery.