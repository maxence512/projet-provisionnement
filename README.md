# Provisionnement IARD avec Python (chainladder)

**Question directrice** : quelle confiance accorder à une estimation de réserves, et qu'est-ce qui la fait varier ?

## Contenu
- Chain-Ladder déterministe (facteurs de développement, CDF, ultimes, réserves)
- Choix du tail factor (courbes exponentielle et inverse power) et sensibilité
- Exclusion de facteurs atypiques
- Mack (erreur-type des réserves) : en cours
- À venir : BF, Cape Cod, bootstrap ODP, rétro-test, dashboard Power BI

## Données
Triangle RAA fourni avec la librairie `chainladder`.

## Reproduire
pip install chainladder pandas numpy scipy statsmodels matplotlib jupyter
Puis exécuter les notebooks dans l'ordre (dossier `notebooks/`).

## État d'avancement
Séances 1 à 3 terminées, séance 4 en cours.