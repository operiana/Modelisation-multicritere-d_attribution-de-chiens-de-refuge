# Modélisation multicritère d'attribution de chiens de refuge

> Projet académique — M1 I2D-MIAGE, Université Paris-Dauphine PSL  
> Décision Collective & Décision Multicritère  
> Auteurs : Gabriella Fernandes Macedo, Oscar Perianayagassamy, Sabana Suresh

---

## Présentation

Ce projet modélise l'attribution de chiens de refuge à différentes familles sous la forme d'un **problème de choix multicritères**. L'objectif est de recommander, pour chaque famille candidate, le ou les chiens les plus compatibles en tenant compte de plusieurs critères simultanément et potentiellement contradictoires.

La méthode retenue est **ELECTRE IS**, une méthode de surclassement qui permet de comparer des alternatives sans les agréger en un score unique, en s'appuyant sur des indices de concordance, des seuils de veto et une relation de surclassement.

---

## Méthodologie

### 1. Matrices de performance

Pour chaque famille (6 au total), une matrice de performance est construite à partir des données issues d'un fichier Excel (`bd_decision.xlsx`). Chaque ligne représente un chien candidat, chaque colonne un critère d'évaluation :

| Critère | Description | Sens |
|---------|-------------|------|
| `g1` | Critère 1 | Minimisation |
| `g5` | Critère 5 | Maximisation |
| `g6` | Critère 6 | Minimisation |
| `g7` | Critère 7 | Maximisation |
| `g8` | Critère 8 | Minimisation |

### 2. Paramètres ELECTRE IS

```python
# Seuils de préférence / indifférence
p = {"g1": 2, "g5": 1/4, "g6": 1, "g7": 1/8, "g8": 100}

# Seuils de veto
v = {"g1": 4, "g5": 2, "g6": 3, "g7": 1/2, "g8": 500}

# Poids pour la concordance globale
w = {"g1": 2/13, "g5": 3/13, "g6": 3/13, "g7": 4/13, "g8": 1/13}

# Seuil de crédibilité
seuil_s = 0.8
```

### 3. Construction de la relation de surclassement

Pour chaque paire de chiens (a, b), on calcule :

1. **Matrices de concordance partielle** — par critère, indique si `a` est au moins aussi bon que `b`
2. **Matrice de concordance globale** — agrégation pondérée des concordances partielles
3. **Matrice de crédibilité** — applique les seuils de veto pour valider ou invalider la relation `aSb`

### 4. Extraction du noyau

La relation de surclassement est représentée sous forme d'un **graphe orienté** (via NetworkX). Le pipeline est :

```
Graphe de surclassement → Graphe réduit (condensation) → Noyau
```

Le **noyau** du graphe réduit correspond à l'ensemble des chiens recommandés pour la famille : les alternatives non dominées et mutuellement incomparables.

---

## Résultats

| Famille | Chiens recommandés (noyau) |
|---------|---------------------------|
| 1 | {2, 5, 6, 23, 24, 28} |
| 2 | {28} |
| 3 | {5, 6, 8, 11, 14, 23, 25, 28} |
| 4 | {5, 6, 8, 27} |
| 5 | {23}, {8} |
| 6 | {24} |

---

## Structure du projet

```
.
├── Projet.ipynb          # Notebook principal — implémentation et résultats
├── bd_decision.xlsx      # Données source (matrices de performance par famille)
└── README.md
```

---

## Stack technique

- **Python 3.9**
- `pandas` — chargement et manipulation des matrices de performance
- `numpy` — calculs matriciels
- `networkx` — représentation et analyse des graphes de surclassement
- `matplotlib` — visualisation des graphes

---

## Lancer le projet

```bash
# Cloner le dépôt
git clone <url-du-repo>
cd <nom-du-repo>

# Installer les dépendances
pip install pandas numpy networkx matplotlib openpyxl jupyter

# Lancer le notebook
jupyter notebook Projet.ipynb
```

> Le fichier `bd_decision.xlsx` doit être présent à la racine pour que le notebook s'exécute correctement.
