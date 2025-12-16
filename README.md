# Exploration de Dataset Open Data

**Niveau** : Master/Ingénieur - Data Engineering

---

## 📋 Description

Analyse complète d'un dataset Open Data avec :
- Audit qualité avancé (patterns de manquants, anomalies, incohérences, biais)
- Pipeline de nettoyage justifié et documenté
- Analyses orientées décision
- Visualisations Plotly interactives
- Utilisation de DuckDB (approche SQL-first)

---

## 🚀 Installation

### Prérequis
- Python 3.8+
- pip

### Installation des dépendances

```bash
pip install -r requirements.txt
```

---

## 📊 Utilisation

### 1. Lancer Jupyter

```bash
# Option A : JupyterLab (recommandé)
jupyter lab

# Option B : Jupyter Notebook
jupyter notebook
```

### 2. Ouvrir le notebook

Ouvrir `analyse_sante_publique.ipynb` dans le navigateur (http://localhost:8888)

### 3. Télécharger les données

Le notebook détecte automatiquement les fichiers CSV/Excel dans le dossier `data/`.

**Si aucun fichier n'est trouvé** :
1. Téléchargez un dataset depuis [data.gouv.fr](https://www.data.gouv.fr)
2. Placez le fichier (CSV ou Excel) dans le dossier `data/`
3. Ré-exécutez les cellules du notebook

### 4. Exécution

Exécutez les cellules dans l'ordre (Shift + Enter) ou utilisez "Run All".

---

## 📁 Structure du Projet

```
.
├── analyse_sante_publique.ipynb    # Notebook principal
├── requirements.txt                # Dépendances Python
├── README.md                       # Ce fichier
└── data/                           # Dossier des données
    └── .gitkeep                    # (dossier vide, placez vos données ici)
```

---

## 🔧 Technologies

- **DuckDB** : Moteur analytique SQL-first
- **Pandas** : Manipulation de données
- **Plotly** : Visualisations interactives
- **NumPy** : Calculs numériques

---

## 📝 Notes

- Les fichiers de données ne sont **pas versionnés** (voir `.gitignore`)
- Le notebook s'adapte automatiquement à la structure de votre dataset
- Exécutez les cellules dans l'ordre pour garantir le bon fonctionnement

---

## 🔧 Commandes Git

```bash
# Cloner le projet
git clone <url-du-repo>
cd OPEN-DATA

# Installer les dépendances
pip install -r requirements.txt

# Lancer Jupyter
jupyter lab
```

---

**Licence** : Open Data (réutilisation libre) - Usage pédagogique
