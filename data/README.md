# Données

> ⚠️ **Aucune donnée n'est versionnée dans ce dépôt.**
> Les fichiers sources proviennent de la CNEP-Banque de Tizi-Ouzou et ont été fournis
> à titre pédagogique. Ils restent confidentiels : le `.gitignore` bloque `*.xlsx` et `*.csv`.

## Fichiers attendus dans `data/raw/`

| Fichier | Granularité | Contenu |
|---|---|---|
| `F_CLIENT.xlsx` | 1 ligne = 1 client | Informations socio-démographiques |
| `F_PRET__1_.xlsx` | 1 ligne = 1 prêt | Caractéristiques contractuelles du prêt |
| `F_REMB.xlsx` | 1 ligne = 1 échéance | Historique mensuel des remboursements |
| `F_BLOQ__1_.xlsx` | 1 ligne = 1 incident | Prêts bloqués / incidents de paiement |
| `F_IMPAYE.xlsx` | 1 ligne = 1 échéance impayée | Retards, soldes, relances, mises en demeure |

## Fichier produit dans `data/processed/`

`dataset_credit_scoring.csv` — généré par `notebooks/01_construction_dataset.ipynb`
(1 990 prêts × 64 colonnes, cible `DEFAUT`, 27,6 % de défauts).
