# Exploring Why Civil Resistance Works

A data analysis project investigating the effectiveness of violent vs. non-violent resistance campaigns, based on the NAVCO 1.2 dataset (1946–2014).

> **Nikolaos Nikolaidis** · Department of Management Science and Technology · Athens University of Economics and Business

---

## Overview

This project replicates and extends the analysis from Erica Chenoweth's seminal research on civil resistance. It examines what factors — particularly mass participation — drive the success of resistance campaigns, using historical data spanning nearly seven decades across the globe.

## Key Questions Explored

1. **Historical Trends** — How has the frequency and success rate of violent vs. non-violent campaigns changed over the decades?
2. **Largest Resistance Campaigns** — Which campaigns achieved the highest popular participation, and did size predict success?
3. **Participation & Success** — How does the percentage of population participating affect the probability of a campaign succeeding?
4. **The 3.5% Tipping Point** — Does the widely cited "3.5% rule" hold up empirically?
5. **Regime Type & Geography** — How do target regime type (Polity V score) and non-violence interact with the probability of success?

## Data Sources

| File | Description |
|------|-------------|
| `data/navco_dataset.tab` | NAVCO 1.2 dataset — 380+ resistance campaigns with outcomes, participation, and tactics |
| `data/NAVCO 1.2 Updated.xlsx` | Updated NAVCO spreadsheet |
| `data/p5v2018.xls` | Polity V dataset — regime type scores per country |

## Methods

- Exploratory data analysis and trend visualization (Matplotlib, Seaborn, Plotnine)
- Logistic regression models predicting campaign success (Statsmodels)
- Confidence interval analysis to locate the participation tipping point
- Case study: Greek resistance campaigns (Civil War 1946–1949 and the anti-junta movement 1973–1974)

## Main Findings

- Non-violent campaigns have become increasingly successful since the 1960s, while violent campaigns stagnated.
- Campaigns with participation above 3.5% of the population succeeded ~89% of the time — though this is not an absolute threshold.
- Participants per capita is the strongest predictor of success in logistic regression models (p < 0.001).
- The full model (participation + logged population + Polity V score) confirms that more democratic target regimes are slightly easier to pressure successfully.

## Setup

```bash
pip install -r requirements.txt
```

Open `Civil Resistance.ipynb` in Jupyter and run all cells.

## Repository Structure

```
Civil-Resitance-Analysis/
├── Civil Resistance.ipynb   # Main analysis notebook
├── data/
│   ├── navco_dataset.tab
│   ├── NAVCO 1.2 Updated.xlsx
│   └── p5v2018.xls
└── images/
    ├── greece_civil_war.jpg
    └── greece_military_rule.jpg
```
