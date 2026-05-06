# Rudology-waste-governance-analysis
rudology-waste-governance-analysis
rudology-waste-governance-analysis/
│
├── data/
│   └── waste_sample.csv
│
├── src/
│   ├── data_generation.py
│   ├── network_model.py
│   ├── analysis.py
│   ├── visualization.py
│
├── notebooks/
│   └── rudology_analysis.ipynb
│
├── outputs/
│   ├── graphs/
│
├── README.md
└── requirements.txt


Simulate Waste Data (rudology dataset)
import pandas as pd
import numpy as np

np.random.seed(42)

cities = ["Paris", "Lyon", "Marseille", "Berlin", "Warsaw"]

data = []

for city in cities:
    for year in range(2018, 2025):
        data.append({
            "city": city,
            "year": year,
            "waste_tons": np.random.randint(500, 5000),
            "recycled_percent": np.random.uniform(20, 80),
            "epr_strength": np.random.uniform(0.2, 1.0)  # governance strength index
        })

df = pd.DataFrame(data)

print(df.head())

Build a “waste governance network”


import networkx as nx

G = nx.Graph()

for _, row in df.iterrows():
    G.add_node(row["city"], waste=row["waste_tons"], epr=row["epr_strength"])

# simulate connections between cities (waste governance influence)
edges = [
    ("Paris", "Lyon"),
    ("Paris", "Berlin"),
    ("Berlin", "Warsaw"),
    ("Lyon", "Marseille"),
    ("Warsaw", "Paris")
]

G.add_edges_from(edges)

print(G.nodes(data=True))


Governance inequality analysis

centrality = nx.degree_centrality(G)

for city, score in centrality.items():
    print(f"{city}: governance centrality = {score}")

    Waste efficiency analysis

    df["efficiency_score"] = df["recycled_percent"] * df["epr_strength"]

city_efficiency = df.groupby("city")["efficiency_score"].mean()

print(city_efficiency.sort_values(ascending=False))

Visualization

import matplotlib.pyplot as plt

city_efficiency.plot(kind="bar")
plt.title("Rudology: Waste Governance Efficiency by City")
plt.xlabel("City")
plt.ylabel("Efficiency Score")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

Spatial logic simulation

# simple classification of governance type

def classify_governance(epr):
    if epr > 0.7:
        return "Strong circular governance"
    elif epr > 0.4:
        return "Moderate governance"
    else:
        return "Weak governance"

df["governance_type"] = df["epr_strength"].apply(classify_governance)

print(df[["city", "governance_type"]].head())

Flow model

flow_matrix = {
    "Paris": {"Berlin": 30, "Lyon": 50},
    "Berlin": {"Warsaw": 40},
    "Lyon": {"Marseille": 60},
    "Warsaw": {"Paris": 20}
}

for source, targets in flow_matrix.items():
    for target, flow in targets.items():
        print(f"{source} → {target}: {flow} waste units")

        Interpretation layer

        def interpret_city(city, df):
    row = df[df["city"] == city].mean(numeric_only=True)

    print(f"\n{city}")
    print("Waste:", row["waste_tons"])
    print("Recycling:", row["recycled_percent"])
    print("EPR strength:", row["epr_strength"])

interpret_city("Paris", df)
interpret_city("Warsaw", df)

README.md

# Rudology Waste Governance Analysis

## Overview
This project models waste management systems using computational and network analysis approaches in the field of rudology (waste governance studies).

It explores:
- Extended Producer Responsibility (EPR) systems
- Waste flow networks between cities
- Circular economy efficiency
- Governance inequality in waste systems

## Methods
- Network analysis (NetworkX)
- Data simulation (Python)
- Statistical analysis (Pandas, NumPy)
- Visualization (Matplotlib)

## Research Relevance
The project connects human geography, environmental governance, and computational social science to analyze territorial waste systems.

## Author
Davit Sidamonidze

