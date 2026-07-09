
<div align="center">

# 💘 Tinder : Le Swipe Paradox
### Ce qu'on dit vouloir ne prédit pas qui on choisit vraiment

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)

</div>

---

## 🎯 Contexte business

L'équipe marketing de Tinder observe une **baisse des matchs** sur la plateforme. Quand les matchs diminuent, les utilisateurs se désengagent et partent — un signal direct pour le business.

Pour agir, encore faut-il comprendre : **qu'est-ce qui rend réellement deux personnes intéressées l'une par l'autre ?** Ce projet s'appuie sur une expérience de speed dating (rendez-vous en face-à-face de 4 minutes, suivis d'enquêtes déclaratives) pour capturer à la fois **ce que les gens disent vouloir** et **ce qui les fait vraiment matcher**.

---

## ❓ Question centrale

**Qu'est-ce qui augmente les chances d'avoir un second date — et les préférences déclarées avant la rencontre suffisent-elles à le prédire ?**

Trois angles complémentaires structurent l'analyse :

| Angle | Question | Méthode |
|---|---|---|
| **1 · Say vs. Do** | Ce qu'on déclare vouloir correspond-il à ce qui nous attire vraiment ? | Comparaison préférences avant / après le date |
| **2 · Gender Difference** | Les hommes et les femmes matchent-ils pour les mêmes raisons ? | T-tests + comparaison H/F |
| **3 · What Really Matters** | Quels attributs prédisent réellement un match ? | Corrélations + régression logistique |

---

## 📊 Dataset

| Variable | Description |
|----------|-------------|
| iid, gender, age, wave | Identification et profil du participant |
| attr1_1, sinc1_1, intel1_1, fun1_1, amb1_1, shar1_1 | Préférences déclarées **avant** le date (100 pts à répartir) |
| attr7_2, sinc7_2, intel7_2, fun7_2, amb7_2, shar7_2 | Préférences redéclarées **après** le date |
| attr, sinc, intel, fun, amb, shar, like | Notes attribuées au partenaire **pendant** le date (1-10) |
| **match** | **Cible : obtention d'un match (0/1)** |

- **8 235 lignes exploitables** (sur 8 378 initiales) | **195 colonnes sources**, réduites aux variables utiles | Source : Speed Dating Dataset (Columbia Business School)

---

## 🔧 Méthodologie

### Étape 1 — Rendre les données exploitables
- Sélection des colonnes pertinentes parmi 195 (préférences déclarées, post-date, notes comportementales, cible)
- Cartographie des valeurs manquantes (bloc `7_2` rempli tardivement) et traitement asymétrique par bloc
- Nettoyage des âges aberrants et vérification de l'équilibre démographique de l'échantillon

### Étape 2 — Say vs. Do
- Calcul des moyennes déclarées avant le date, comparées par genre (T-tests sur les 6 attributs)
- Comparaison avant / après le date pour isoler le **Swipe Paradox**
- Validation statistique des écarts observés

### Étape 3 — Ce qui prédit vraiment un match
- Corrélations entre attributs perçus pendant le date et obtention d'un match
- Comparaison des corrélations par genre
- Entraînement d'un modèle de **régression logistique** (7 attributs comportementaux → probabilité de match)

### Étape 4 — Recommandations
- Synthèse des 3 angles et traduction en recommandations produit pour Tinder

---

## 📈 Résultats

| Indicateur | Valeur |
|---|---|
| Écart Say vs. Do sur l'attractivité | **+9.7 pts** (22.4 → 32.1) |
| Attribut le plus prédictif d'un match | Appréciation globale (coef. 0.603) |
| 2ème meilleur prédicteur | Fun (coef. 0.400) |
| AUC-ROC du modèle | **0.773** |
| Recall classe "match" | 0.08 (classes déséquilibrées, ~16% de matchs) |

> **Le paradoxe :** sur le papier, intelligence (20.2%) et sincérité (17.4%) sont jugées presque aussi importantes que l'attractivité (22.4%). En face-à-face, l'attractivité explose (+9.7 pts) tandis que l'intelligence (-5.1) et la sincérité (-3.7) reculent.

---

## 💡 Insights clés

- **Le Swipe Paradox est réel et mesurable** : les gens ne savent pas ce qui les attire vraiment — l'écart Say vs. Do est statistiquement significatif (p-value = 0.0 sur les 6 attributs, T-tests).
- **Le fun et l'alchimie globale priment sur les qualités "rationnelles"** : sincérité et ambition ont même un effet légèrement négatif sur la probabilité de match.
- **Hommes et femmes sont plus alignés qu'attendu** dans leurs décisions réelles, avec une nuance : les femmes sont plus sensibles au fun et aux intérêts communs, les hommes légèrement plus à l'ambition.
- **Un AUC-ROC de 0.773** montre que 7 attributs comportementaux suffisent à prédire un match dans 77% des cas — sans recourir aux préférences déclarées.

---

## 🚀 Prochaines étapes

**Score de compatibilité dynamique** — construire un score basé sur les attributs comportementaux (fun, intérêts communs, appréciation globale) plutôt que sur les préférences auto-déclarées ou la seule proximité géographique.

**Shadow Profiling** — enrichir le modèle avec des signaux comportementaux captés en continu (swipes, temps passé sur un profil) pour affiner la prédiction au-delà d'un date ponctuel.

---

## 📁 Structure du repo

```
tinder-swipe-paradox-analysis/
├── Tinder_Project.ipynb           # Notebook complet : nettoyage, EDA, stats, modélisation
├── Speed+Dating+Data.csv          # Dataset source
├── Speed+Dating+Data+Key.doc      # Dictionnaire des variables
├── Angles.png                     # Visualisation des 3 angles d'analyse
├── Say vs Do.png                  # Graphique central : préférences avant/après
└── README.md
```

---

## 👤 Auteur

**Isaac Prudent**

[GitHub](https://github.com/isaacprdnt)
