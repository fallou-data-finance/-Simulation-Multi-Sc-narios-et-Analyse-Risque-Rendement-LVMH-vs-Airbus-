# Simulation Multi‑Scénarios et Analyse Risque‑Rendement (LVMH vs Airbus)

## 🎯 Objectif du projet
Ce projet analyse la performance et le risque de portefeuilles composés des actions **LVMH** et **Airbus**, selon différents scénarios d’allocation et sur plusieurs horizons d’investissement.  
L’objectif est d’identifier le portefeuille optimal en fonction du **couple rendement‑risque** et de l’horizon de placement.

---

## 📁 Scénarios étudiés
L’investisseur place **1 000 000 €** dans l’un des 5 portefeuilles suivants :

- **Scénario 1 :** 100 % LVMH  
- **Scénario 2 :** 75 % LVMH – 25 % Airbus  
- **Scénario 3 :** 50 % LVMH – 50 % Airbus  
- **Scénario 4 :** 25 % LVMH – 75 % Airbus  
- **Scénario 5 :** 100 % Airbus  

---

## ⏳ Horizons d’investissement

- **1 an** → 250 jours de bourse  
- **3 ans** → 750 jours  
- **5 ans** → 1250 jours  
- **10 ans** → 2500 jours  

Chaque horizon est analysé selon :

✅ rendements composés  
✅ profits & pertes (P&L)  
✅ volatilité annualisée  
✅ ratio de Sharpe  

---

## 📊 Méthodologie
- Importation des prix historiques depuis un fichier Excel  
- Calcul des rendements journaliers (`pct_change()`)  
- Calcul du rendement total pour chaque période  
- Construction des portefeuilles via pondérations `w.T @ Σ @ w`  
- Analyse des risques et des performances  
- Comparaison multi-horizons

---

## ✅ Résultats clés

### 🔹 Horizons courts & moyens (1Y, 3Y, 5Y)
- **Airbus surperforme nettement LVMH**  
- Portefeuilles avec forte pondération Airbus → meilleurs Sharpe ratios  
- Meilleure efficacité rendement‑risque : scénarios **50/50**, **25/75** et **100 % Airbus**

### 🔹 Horizon long (10Y)
- **LVMH devient l’actif le plus performant**  
- Rendement : +290 %  
- Volatilité plus faible qu’Airbus  
- Sharpe ratio nettement supérieur  

👉 **À long terme, LVMH surpasse Airbus en performance ajustée du risque.**

---

## ✅ Conclusion générale

- **Airbus est optimal à court et moyen terme (1Y–5Y)**  
- **LVMH devient optimal sur le long terme (10Y)**  
- **Les portefeuilles mixtes** offrent les meilleurs compromis rendement‑risque  
- Le choix du portefeuille dépend directement **de l’horizon d’investissement** et **du profil de risque** de l’investisseur.

---

##  Technologies utilisées
- Python  
- Pandas  
- NumPy  
- Matplotlib (optionnel)  
- Jupyter Notebook  

---

## 📄 Fichier principal
`Simulation Multi‑Scenarios et Analyse Risque‑Rendement (LVMH vs Airbus).ipynb`

---

## 👤 Auteur  
**Fallou Gueye** — Étudiant M1 Big Data & Data Science en Finance  
ESG Finance – Paris La Défense
