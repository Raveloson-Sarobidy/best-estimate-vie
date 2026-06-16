# best-estimate-vie
Modélisation Best Estimate Vie — provisions Solvabilité II sous Python


# Modélisation Best Estimate Vie — Solvabilité II

## Contexte métier

En assurance Vie, Solvabilité II impose aux assureurs de calculer leurs provisions
techniques en Best Estimate (BE) — la valeur actuelle probable des flux futurs
(prestations, rachats, primes) actualisée à la courbe des taux EIOPA.

Ce projet modélise ce calcul sur un portefeuille fictif de 1000 contrats
épargne/décès et analyse la sensibilité du Best Estimate aux hypothèses actuarielles.

---

## Structure du projet

| Module | Fichier | Description |
|---|---|---|
| 1 | `module1_donnees.py` | Portefeuille, table de mortalité, taux de rachat, courbe EIOPA |
| 2 | `module2_best_estimate.py` | Projection des flux et calcul du Best Estimate |
| 3 | `module3_sensibilites.py` | Analyse de sensibilité aux hypothèses |

---

## Hypothèses du modèle

- **Portefeuille** : 1 000 contrats, âges 30-70 ans, capitaux 10k-100k€
- **Mortalité** : table TD 88-90 approchée par loi de Makeham
- **Rachats** : courbe en U par ancienneté (8% an 0 → 2% an 5-7 → 3% long terme)
- **Actualisation** : courbe EIOPA simplifiée (taux zéro-coupon 1-40 ans)

---

## Résultats clés

Les flux projetés couvrent trois composantes :
- **Prestations décès** : versement du capital aux bénéficiaires
- **Rachats** : remboursement anticipé aux assurés
- **Primes** : encaissements futurs venant en déduction

Le Best Estimate est la valeur actuelle nette de ces flux à la courbe EIOPA.
L'analyse de sensibilité mesure l'impact d'un choc sur chaque hypothèse.

---

## Visualisations

### Module 1 — Données & Hypothèses
![Module 1](module1_hypotheses.png)

### Module 2 — Best Estimate
![Module 2](module2_best_estimate.png)

### Module 3 — Sensibilités
![Module 3](module3_sensibilites.png)

---

## Outils utilisés

- Python 3.9
- numpy, pandas, matplotlib

---

## Limites et extensions possibles

- **Table de mortalité** : TD 88-90 simplifiée — en pratique tables réglementaires ISFA
- **Rachats dynamiques** : taux fixes ici — en pratique dépendance aux taux de marché
- **Courbe EIOPA** : simplifiée — en pratique publication mensuelle EIOPA
- **Chargements** : non modélisés ici — à intégrer pour un BE complet

---

## Auteur

**Hasina Raveloson**
Master Actuariat — ISUP Sorbonne Université
ravelosonsarobidy7@gmail.com
[LinkedIn](https://www.linkedin.com/in/hasina-sarobidy-raveloson)
