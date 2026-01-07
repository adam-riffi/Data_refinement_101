# Data Refinement 101

## 📋 Description

Cours d'introduction au raffinement et au nettoyage de données. Ce projet présente les techniques fondamentales de préparation et de transformation de données à travers un cas pratique : l'analyse des ventes d'un café.

## 🎯 Objectifs

- Comprendre les principes de base du nettoyage de données
- Identifier et traiter les valeurs manquantes, erreurs et incohérences
- Appliquer des transformations pour obtenir un jeu de données exploitable
- Calculer des KPIs (Key Performance Indicators) à partir de données nettoyées

## 📂 Structure du Projet

```
Data_refinement_101/
├── Data/
│   ├── dirty_cafe_sales.csv          # Données brutes (avec erreurs)
│   └── Cleaned_Final_DataSet.csv     # Données nettoyées (sortie)
├── Notebook/
│   ├── Exploration And Cleaning.ipynb # Exploration et nettoyage des données
│   └── Transformation.ipynb           # Analyse des KPIs et transformations
├── Report/                            # Dossier pour les rapports d'analyse
├── requirements.txt                   # Dépendances Python
└── README.md                          # Ce fichier
```

## 🚀 Installation

1. Clonez ce dépôt :
```bash
git clone https://github.com/votre-username/Data_refinement_101.git
cd Data_refinement_101
```

2. Créez un environnement virtuel (recommandé) :
```bash
python -m venv venv
venv\Scripts\activate  # Windows
# ou
source venv/bin/activate  # Linux/Mac
```

3. Installez les dépendances :
```bash
pip install -r requirements.txt
```

## 📊 Utilisation

### 1. Exploration et Nettoyage

Ouvrez le notebook [Exploration And Cleaning.ipynb](Notebook/Exploration%20And%20Cleaning.ipynb) pour :
- Explorer le jeu de données brut
- Identifier les problèmes de qualité des données
- Nettoyer les valeurs manquantes et erreurs
- Corriger les types de données

### 2. Transformation et Analyse des KPIs

Ouvrez le notebook [Transformation.ipynb](Notebook/Transformation.ipynb) pour :
- Appliquer des transformations avancées
- Calculer les indicateurs de performance
- Générer le fichier de données nettoyées final

## 🔧 Problèmes Traités

Le projet aborde les problèmes de qualité de données suivants :

- **Valeurs manquantes** : `NaN`, chaînes vides
- **Valeurs d'erreur** : `ERROR`, `UNKNOWN`
- **Types incorrects** : colonnes numériques importées comme texte
- **Dates invalides** : formats de dates incohérents
- **Incohérences** : relations entre colonnes (Quantity × Price Per Unit = Total Spent)
- **Lignes inexploitables** : données insuffisantes pour les calculs

## 📈 Données

### Données source : `dirty_cafe_sales.csv`

Contient les transactions d'un café avec plusieurs problèmes de qualité :
- Transaction ID
- Item (produit)
- Quantity (quantité)
- Price Per Unit (prix unitaire)
- Total Spent (montant total)
- Payment Method (méthode de paiement)
- Location (emplacement)
- Transaction Date (date de transaction)

### Données nettoyées : `Cleaned_Final_DataSet.csv`

Version finale après nettoyage et validation.

## 👨‍💻 Auteur

Adam Riffi

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.
