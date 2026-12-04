# Prédire la performance énergétique des maisons françaises

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Yannisloum63/dpe-house-energy-prediction/blob/main/notebook.ipynb)

On prédit la performance énergétique d'une maison à partir de ses seules caractéristiques physiques
(surface, période de construction, isolation, chauffage, zone climatique...), à partir des
diagnostics de performance énergétique (DPE) publiés par l'ADEME. Le problème est traité de deux façons :

| Tâche | Cible | Description |
| --- | --- | --- |
| Régression | `conso_5_usages_par_m2_ep` | Consommation annuelle d'énergie primaire, en kWh/m²/an |
| Classification | `etiquette_dpe` | Étiquette énergétique, 7 classes de A à G |

## Ouvrir le notebook

- **Dans Colab** : le badge ci-dessus ouvre la dernière version de `notebook.ipynb` publiée sur GitHub.
- **En local** : `pip install -r requirements.txt`, puis ouvrir `notebook.ipynb`.

Le notebook télécharge lui-même les données depuis ce dépôt, à une version figée : aucun fichier n'est à
transférer. Une exécution complète prend environ 35 minutes sur un portable récent, davantage sur Colab.

`what_did_not_work.ipynb` recense les pistes essayées puis abandonnées.

## Données

- **Source** : [DPE Logements existants (depuis juillet 2021)](https://data.ademe.fr/datasets/dpe03existant), ADEME,
  également publié sur [data.gouv.fr](https://www.data.gouv.fr/datasets/dpe-logements-existants-depuis-juillet-2021).
- **Licence** : [Licence Ouverte / Open Licence 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/).
- **Jeu complet** : environ 15,9 millions de DPE et 230 colonnes, dont 4,7 millions de maisons.
- **Notre échantillon** : `data/dpe_houses.csv.gz`, 80 000 diagnostics de maisons de la région 84, extraits
  le 17/11/2026. Les DPE remplacés sont retirés et l'échantillon est stratifié selon l'étiquette.
- **Découpage** : `data/splits/assignments.csv.gz`, environ 60 % train, 20 % validation et 20 % test.
  Les diagnostics d'un même bâtiment restent dans le même ensemble.

Détails : [chargement, variables et découpage](docs/data_preparation.md) ·
[valeurs extrêmes](docs/outlier_review.md).

Pour extraire de nouveau l'échantillon depuis l'API de l'ADEME :

```bash
pip install -r requirements.txt
python scripts/extract_dpe.py --region 84 --n 80000
```

## Fuite de la cible

Depuis la réforme de juillet 2021, l'étiquette DPE est la moins bonne de deux classes : l'une calculée
à partir de la consommation d'énergie primaire, l'autre à partir des émissions de gaz à effet de serre.
Toutes les colonnes calculées par la méthode officielle 3CL (consommations, émissions, coûts, besoins,
déperditions) sont donc exclues des entrées des modèles. `emission_ges_5_usages_par_m2` et `etiquette_ges`
restent dans le fichier uniquement pour illustrer cette règle dans l'analyse exploratoire.

## Structure du dépôt

```
notebook.ipynb              notebook principal : exploration, modèles, réglage, test final
what_did_not_work.ipynb     pistes essayées puis abandonnées
data/                       échantillon et découpage train / validation / test
docs/                       préparation des données et examen des valeurs extrêmes
reports/outliers_train/     graphiques et tableaux utilisés par docs/outlier_review.md
scripts/extract_dpe.py      extraction reproductible de l'échantillon depuis l'API de l'ADEME
scripts/prepare_data.py     découpage par bâtiment et remplacement des entrées suspectes par NaN
scripts/inspect_outliers.py graphiques des valeurs extrêmes du train
tests/                      tests des scripts (python -m unittest discover -s tests)
requirements.txt            bibliothèques Python nécessaires
```

## Présentation

[Slides de soutenance](https://docs.google.com/presentation/d/1ugluI0EDMYisM1GfDSaZXPWNe0UTDOh19wzQB7t3W1s/edit) — version partagée à compléter.

## Planning

[Planning et répartition des tâches](https://docs.google.com/spreadsheets/d/1p3WM9Ru5RT2jJuyxUvpzaOwex7UnbAlDauQU4YWrPl0/edit).
