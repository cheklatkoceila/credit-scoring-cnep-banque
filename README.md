# 🏦 Credit Scoring par Intelligence Artificielle — CNEP-Banque Tizi-Ouzou

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

> **EN —** End-to-end credit-scoring project built on an anonymized extract of real loan data from
> CNEP-Banque (Tizi-Ouzou, Algeria): a 5-source ETL pipeline produces a loan-level dataset
> (1,990 loans, 27.6 % defaults), then Logistic Regression, Random Forest and XGBoost are trained
> and compared. **Raw data are not included** (confidential).

Projet pluridisciplinaire de 4ᵉ année — option Intelligence Artificielle, UMMTO (promotion 2025/2026).
Le rapport complet est disponible dans [`docs/`](docs/Rapport_de_stage_credit_scoring_CNEP.pdf).

## 🎯 Problématique

Est-il possible de concevoir un système automatisé d'évaluation du risque de crédit, basé sur
l'IA, à partir des données réelles d'une banque algérienne ?

## 🧭 Démarche

1. **Pipeline ETL** — cinq fichiers Excel hétérogènes (clients, prêts, remboursements, incidents,
   impayés) sont nettoyés, agrégés au niveau du prêt puis fusionnés (left join sur `N_PRET`).
2. **Construction de la cible `DEFAUT`** — union de quatre signaux (prêt bloqué, incident
   enregistré, anomalie de remboursement, impayé/mise en demeure), par principe de prudence bancaire.
3. **Modélisation** — Régression Logistique (baseline interprétable), Random Forest et XGBoost,
   avec même découpage stratifié 60 % / 40 %, gestion du déséquilibre de classes
   (`class_weight`, `scale_pos_weight`) et jeux de validation internes pour éviter le data leakage.
4. **Évaluation** — AUC-ROC, rappel, F1 et précision sur la classe « défaut », courbes
   d'apprentissage et de loss, seuils de décision empiriques (0,45 pour LR/RF, 0,40 pour XGBoost).

## 📊 Résultats (jeu de test : 796 prêts)

| Modèle | Accuracy | AUC-ROC | F1 (défaut) | Précision | Rappel | AP |
|---|---|---|---|---|---|---|
| Régression Logistique | 0.8819 | 0.9225 | 0.7920 | 0.7716 | 0.8136 | 0.8988 |
| Random Forest | 0.9648 | **0.9922** | 0.9369 | 0.9286 | **0.9455** | 0.9844 |
| **XGBoost** | **0.9698** | 0.9910 | **0.9450** | **0.9537** | 0.9364 | **0.9850** |

> Les scores exacts d'XGBoost peuvent varier de quelques millièmes selon la version de la
> bibliothèque installée. Voir aussi la section [Limites connues](#-limites-connues) avant
> d'interpréter ces chiffres.

<p align="center">
  <img src="reports/figures/modeling/02_roc_curves.png" width="48%" alt="Courbes ROC"/>
  <img src="reports/figures/modeling/07_feature_importance.png" width="48%" alt="Importance des features"/>
</p>

<p align="center">
  <img src="reports/figures/modeling/01_confusion_matrices.png" width="70%" alt="Matrices de confusion"/>
</p>

## 🗂️ Structure du dépôt

```
credit-scoring-cnep-banque/
├── data/
│   ├── raw/                  # fichiers sources .xlsx (NON versionnés)
│   ├── processed/            # dataset_credit_scoring.csv (NON versionné)
│   └── README.md             # description des données attendues
├── notebooks/
│   ├── 01_construction_dataset.ipynb      # pipeline ETL + EDA → dataset final
│   ├── 02_modelisation_evaluation.ipynb   # entraînement, comparaison, choix du modèle
│   └── archive/02_modelisation_v1.ipynb   # itération précédente (conservée pour l'historique)
├── reports/figures/
│   ├── eda/                  # visualisations de l'ETL et de l'analyse exploratoire
│   ├── modeling/             # ROC, PR, matrices de confusion, learning curves, importances…
│   └── exploration/          # premières explorations
├── docs/                     # rapport de projet (PDF)
├── requirements.txt
└── README.md
```

## ▶️ Reproduire les résultats

```bash
git clone https://github.com/cheklatkoceila/credit-scoring-cnep-banque.git
cd credit-scoring-cnep-banque
python -m venv .venv && source .venv/bin/activate      # Windows : .venv\Scripts\activate
pip install -r requirements.txt

# 1. Déposer les 5 fichiers sources dans data/raw/ (voir data/README.md)
# 2. Exécuter dans l'ordre :
cd notebooks
jupyter notebook   # 01_construction_dataset.ipynb puis 02_modelisation_evaluation.ipynb
```

Le notebook 01 écrit `data/processed/dataset_credit_scoring.csv` et les figures dans
`reports/figures/eda/` ; le notebook 02 lit ce CSV et écrit dans `reports/figures/modeling/`.

## 🔒 Confidentialité

Les fichiers sources ont été fournis par la CNEP-Banque à titre pédagogique. Ils ne sont pas
publiés ici. Seuls le code, des figures agrégées et le rapport sont versionnés.

## ⚠️ Limites connues

- **Taille et ancienneté des données** : moins de 2 000 prêts, historique arrêté à 2018
  (risque de *concept drift*), pas de variables macroéconomiques.
- **Seuils de décision empiriques** : à optimiser via analyse coût-bénéfice ou courbe ROC.
- **Redondance entre la cible et certaines features** : `DEFAUT` est défini à partir de signaux
  (anomalie de remboursement, retards/mises en demeure) qui figurent aussi parmi les variables
  d'entrée (`a_eu_anomalie`, `total_retard`, `a_mise_en_demeure`…). Sur le dataset, une simple
  règle à trois conditions sur ces variables retrouve 95,5 % des étiquettes (précision 100 %,
  rappel 83,6 %). Les scores très élevés des modèles d'ensemble reflètent donc en partie cette
  redondance ; une évaluation sur une cible définie à horizon futur, ou sans ces variables, est
  la piste prioritaire pour mesurer le pouvoir prédictif réel.
- **Interprétabilité** : XGBoost est le plus performant mais le moins transparent ; la Régression
  Logistique reste plus défendable pour justifier un refus de crédit.

## 👥 Équipe

Projet réalisé par **Hamrani Mohand Ouidir, Baara Melissa, Abbou Sarah et Cheklat Koceila**,
encadré par **Dr. Lazib Samia**, dirigé par **Mr. Kebal** (CNEP-Banque Tizi-Ouzou).
Université Mouloud Mammeri de Tizi-Ouzou — Faculté de Génie Électrique et Informatique.
