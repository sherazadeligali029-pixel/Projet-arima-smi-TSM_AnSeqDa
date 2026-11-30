# Modélisation et prévision de la volatilité journalière de l'indice SMI par approche ARIMA

Projet du cours TSM_AnSeqdata (MSE HES-SO).

## Question du projet
Peut-on prévoir la volatilité journalière du SMI (indice boursier suisse) avec un modèle ARIMA ?

## Données
- Indice : SMI (symbole Yahoo Finance : `^SSMI`)
- Période : 2016-01-01 à 2026-11-30
- Fichier : `data/smi_prices.csv` (prix de clôture quotidiens)

## Contenu du dépôt
| Dossier / fichier | Rôle |
|---|---|
| `notebooks/01_donnees.ipynb` | Téléchargement et nettoyage des données |
| `notebooks/02_modele_arima.ipynb` | Modèle ARIMA (à venir) |
| `notebooks/03_prevision.ipynb` | Prévision et comparaison (à venir) |
| `data/` | Données |
| `figures/` | Graphiques |
| `presentation/` | Slides |

## Comment lancer les notebooks
Ouvrir le notebook dans Google Colab, puis `Exécution > Tout exécuter`.
