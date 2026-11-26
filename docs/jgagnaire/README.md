# Brew Beans — Julie Gagnaire
## Objectif
Corriger BB-041 : 40 à 45 EUR.
## Données
43 transactions · CA : 453.20 EUR.
## Exécution
Prérequis : activer l’environnement Python du J1 avec pandas installé.
Depuis la racine du dépôt :
```bash
python scripts/prenom-nom/preparer_ventes.py
```
## Vérifications
43 transactions et 453.20 EUR.
Contrôle BB-041 : montant corrigé à 45 EUR.
## Ressource
[pandas](https://pandas.pydata.org/docs/)

## Impact de la correction BB-041
- Transactions : 43 → 43
- Montant BB-041 : 40 EUR → 45 EUR
- Chiffre d’affaires : 448.20 EUR → 453.20 EUR