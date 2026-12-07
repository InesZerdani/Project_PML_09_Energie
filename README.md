# Prévision probabiliste de la production solaire (Sujet 9 — Énergie)

Projet de groupe — Probabilistic Machine Learning and Uncertainty Quantification (MSc2 IA, ECE Paris, 2026–2027)
Groupe : Ines Lylia ZERDANI, Sidi HAMADI, Patrick Yvan EYIKE, Philémon VITTET

## Objectif
Prévoir le facteur de charge horaire du parc solaire allemand à partir de la météo, avec une incertitude
probabiliste, et comparer trois approches : réseau classique (MSE), MC Dropout et Deep Ensembles.
Évaluation : précision, NLL, CRPS, Brier, calibration (ECE, temperature scaling),
distribution shift (hiver, capteur biaisé) et prédiction conforme.

## Données (à télécharger, non incluses dans le dépôt)
Placer ces deux fichiers dans `data/` :
- Production : https://data.open-power-system-data.org/time_series/2020-10-06/time_series_60min_singleindex.csv
- Météo : https://data.open-power-system-data.org/weather_data/2020-09-16/weather_data.csv

Source : Open Power System Data (OPSD), Allemagne, 2015–2019.

## Installation
```bash
pip install -r requirements.txt
```

## Reproduire les résultats
Ouvrir `projet_uq_solaire.ipynb` et exécuter toutes les cellules dans l'ordre (graine fixée : 42).
Les figures sont écrites dans `figures/` et les tableaux dans `resultats/`.

## Structure
```
data/                    données OPSD (non versionnées)
figures/                 diagrammes de fiabilité, incertitude épistémique, prévision
resultats/               tableaux de métriques (CSV)
projet_uq_solaire.ipynb  notebook complet (blocs 1 à 13)
requirements.txt         dépendances
```

## Méthodes
- Modèle : y | x ~ N(μ(x), σ²(x)), perte = NLL gaussienne, weight decay = prior gaussien (MAP)
- Incertitude : MC Dropout (50 passages), Deep Ensemble (5 réseaux)
- Calibration : temperature scaling sur σ
- Robustesse : entraînement mars–octobre, test hiver (OOD) et capteur de rayonnement biaisé de +30 %
- Conforme : split conformal normalisé, couverture cible 90 %
