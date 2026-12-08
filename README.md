# Détection des fraudes financières par analyse de graphes

Projet ING 5 DATA/IA – ECE 2026/2027.

Analyse d'un réseau synthétique de 12 comptes et 20 transactions : construction du graphe orienté pondéré,
centralités, connectivité, communautés (Louvain) et modularité, analyse dynamique sur 3 snapshots,
et score de suspicion par compte.

## Contenu

- `fraud_detection_graph.ipynb` : notebook complet (étapes 1 à 6 et conclusion)
- `data/accounts.csv` : comptes (nœuds)
- `data/transactions.csv` : transactions (arêtes)
- `requirements.txt` : dépendances Python

## Lancer le notebook

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter notebook fraud_detection_graph.ipynb
```

> Le jeu de données est synthétique et pédagogique : les résultats désignent des structures suspectes, pas des preuves de fraude.
