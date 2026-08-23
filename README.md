# 🧠 Mental Health & Cardiovascular Disease Clustering

An **unsupervised machine learning project** designed to explore patterns between **mental health indicators and cardiovascular disease (CVD) risk factors**.

The project applies clustering techniques to identify distinct participant phenotypes based on mental-health and cardiovascular characteristics and provides visualizations for interpreting the resulting clusters.

---

## 📌 Project Overview

Mental health conditions such as **anxiety and depression** may coexist with cardiovascular risk factors. Understanding patterns within these multidimensional variables can help identify groups with similar mental-health and cardiovascular profiles.

This project uses **unsupervised machine learning** to:

* Explore relationships between mental-health and cardiovascular variables.
* Identify naturally occurring participant clusters.
* Compare cardiovascular and psychological characteristics across clusters.
* Visualize distinct mental-health–CVD phenotypes.
* Evaluate the quality and stability of the clustering solution.

> **Note:** This project is intended for research and exploratory data analysis. The identified clusters should not be interpreted as clinical diagnoses.

---

## 🎯 Objectives

1. Preprocess and standardize mental-health and cardiovascular data.
2. Perform exploratory data analysis on the selected features.
3. Examine correlations between psychological and cardiovascular variables.
4. Apply unsupervised clustering algorithms to identify participant subgroups.
5. Determine an appropriate number of clusters using clustering evaluation metrics.
6. Characterize each cluster based on its mental-health and cardiovascular profile.
7. Generate interpretable visualizations for comparing the identified phenotypes.

---

## 📂 Project Structure

```text
mental-health-cvd-clustering/
│
├── notebooks/
│   └── clustering_analysis.ipynb
│
├── visualizations/
│   ├── mental_health_cvd_clustering.png
│   ├── dendrogram.png
│   ├── phenotype_radar_charts.png
│   ├── cluster_comparison_bars.png
│   ├── cluster_heatmap.png
│   ├── anxiety_depression_clustering.png
│   ├── feature_correlations.png
│   ├── feature_distributions.png
│   └── cluster_quality_metrics.png
│
├── data/
│   ├── mental_health_cvd_dataset.csv
│   ├── clustering_results_detailed.csv
│   └── cluster_summary_statistics.csv
│
├── docs/
│   └── clustering_analysis_report.txt
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🔬 Analysis Workflow

The overall analysis pipeline is:

```text
Dataset
   ↓
Data Cleaning
   ↓
Feature Selection
   ↓
Exploratory Data Analysis
   ↓
Feature Standardization
   ↓
Clustering Analysis
   ↓
Cluster Quality Evaluation
   ↓
Phenotype Characterization
   ↓
Visualization & Interpretation
```

### 1. Data Preprocessing

The dataset is inspected and prepared before clustering.

Typical preprocessing steps include:

* Checking missing values
* Removing or handling invalid observations
* Selecting relevant variables
* Checking feature distributions
* Standardizing numerical variables

Standardization is particularly important because cardiovascular and mental-health variables can have substantially different measurement scales.

---

### 2. Exploratory Data Analysis

Exploratory analysis is performed to understand the underlying structure of the dataset before clustering.

Generated outputs include:

* Feature distributions
* Mental-health variable comparisons
* Cardiovascular risk-factor distributions
* Feature correlation analysis

---

### 3. Feature Standardization

Selected features are standardized before clustering using techniques such as:

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

Standardization transforms variables so that features with larger numerical ranges do not dominate the clustering process.

---

## 🤖 Clustering Analysis

The project investigates unsupervised clustering methods to identify groups of participants with similar characteristics.

Depending on the analysis implemented in the notebook, methods may include:

* **K-Means Clustering**
* **Agglomerative Hierarchical Clustering**
* **Hierarchical clustering with dendrogram analysis**

The resulting clusters represent data-driven participant phenotypes rather than predefined diagnostic categories.

---

## 📊 Cluster Evaluation

Clustering performance can be assessed using metrics such as:

### Silhouette Score

Measures how well observations fit within their assigned cluster compared with neighboring clusters.

Higher values generally indicate better-defined clusters.

### Davies–Bouldin Index

Evaluates similarity between clusters.

Lower values generally indicate better cluster separation.

### Calinski–Harabasz Score

Measures the ratio between between-cluster dispersion and within-cluster dispersion.

Higher values generally indicate better-defined clustering structure.

---

## 📈 Visualizations

The project generates several visualizations for interpreting the clustering results.

### Mental Health–CVD Clustering

`mental_health_cvd_clustering.png`

Provides an overview of the identified participant clusters.

### Dendrogram

`dendrogram.png`

Visualizes hierarchical relationships between observations and helps investigate possible cluster structures.

### Phenotype Radar Charts

`phenotype_radar_charts.png`

Provides a multidimensional comparison of cluster characteristics.

### Cluster Comparison

`cluster_comparison_bars.png`

Compares selected feature values across the identified clusters.

### Cluster Heatmap

`cluster_heatmap.png`

Provides an overview of how important characteristics vary across clusters.

### Anxiety–Depression Clustering

`anxiety_depression_clustering.png`

Examines clustering patterns associated with anxiety and depression indicators.

### Feature Correlations

`feature_correlations.png`

Displays relationships between mental-health and cardiovascular variables.

### Feature Distributions

`feature_distributions.png`

Shows the distributions of selected variables in the dataset.

### Cluster Quality Metrics

`cluster_quality_metrics.png`

Summarizes quantitative measures used to evaluate the clustering solution.

---

## 📁 Output Data

### `clustering_results_detailed.csv`

Contains participant-level clustering results and associated analytical outputs.

### `cluster_summary_statistics.csv`

Contains summary statistics for each identified cluster and is useful for interpreting the resulting phenotypes.

---

## 🛠️ Technologies Used

* **Python**
* **Google Colab / Jupyter Notebook**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **SciPy**
* **Matplotlib**
* **Seaborn**

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/mental-health-cvd-clustering.git
cd mental-health-cvd-clustering
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Analysis

Open:

```text
notebooks/clustering_analysis.ipynb
```

using **Google Colab** or **Jupyter Notebook**.

For Jupyter Notebook:

```bash
jupyter notebook notebooks/clustering_analysis.ipynb
```

Run the notebook cells sequentially to reproduce the preprocessing, clustering, evaluation, and visualization workflow.

---

## 📊 Example Analysis Pipeline

```python
import pandas as pd

from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

# Load dataset
df = pd.read_csv("data/mental_health_cvd_dataset.csv")

# Select features
X = df[selected_features]

# Standardize
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Clustering
model = KMeans(n_clusters=3, random_state=42)
clusters = model.fit_predict(X_scaled)

# Evaluate
score = silhouette_score(X_scaled, clusters)

print("Silhouette Score:", score)
```

The exact implementation and selected features should be referred to in `clustering_analysis.ipynb`.

---

## 🧠 Interpretation

The clustering framework is designed to identify **data-driven mental-health–cardiovascular phenotypes**.

For example, clustering may reveal groups characterized by different combinations of:

* Mental-health burden
* Anxiety/depression indicators
* Cardiovascular risk factors
* Physiological characteristics
* Overall combined risk profiles

These patterns can support further investigation into the relationship between psychological health and cardiovascular risk.

Cluster labels should be interpreted based on the actual feature statistics rather than assigning clinical meaning solely from the clustering algorithm.

---

## ⚠️ Limitations

* Unsupervised clusters represent statistical patterns and not clinical diagnoses.
* Results depend on the features included in the analysis.
* Clustering performance may vary with preprocessing and algorithm selection.
* Associations identified through clustering do not establish causality.
* Clinical validation is required before applying the identified phenotypes to healthcare decision-making.

---

## 🔮 Future Scope

Future development could include:

* Validation using larger and more diverse datasets.
* Comparison of additional clustering algorithms.
* PCA, t-SNE, or UMAP-based dimensionality reduction.
* Cluster stability analysis.
* Longitudinal analysis of mental-health and cardiovascular outcomes.
* Predictive modeling based on the discovered phenotypes.
* External clinical validation of identified clusters.

---

## 📜 License

This project is distributed under the terms specified in the `LICENSE` file.

---

## ⚕️ Disclaimer

This repository is intended for **academic, educational, and research purposes only**.

The clustering results are exploratory and should **not be used for medical diagnosis, treatment decisions, or clinical risk assessment without appropriate clinical validation**.
