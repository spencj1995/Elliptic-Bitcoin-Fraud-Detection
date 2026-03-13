# Graph-Based Fraud Detection in Bitcoin Transactions

## Overview

This project explores fraud detection in cryptocurrency transaction networks using the **Elliptic Bitcoin Transaction Dataset**. The goal is to understand structural, temporal, and feature-based signals that distinguish illicit transactions from legitimate ones.

This repository begins with an **Exploratory Data Analysis (EDA)** of the dataset to understand:

* class imbalance in fraud detection
* transaction feature distributions
* temporal patterns of activity
* structural properties of the transaction graph
* connectivity patterns of fraudulent nodes

The insights from this EDA will later guide the development of **graph-based machine learning models**, including Graph Neural Networks (GNNs).

---

## Dataset

The dataset used in this project is the **Elliptic Bitcoin Transaction Dataset**, which models Bitcoin transactions as a graph.

Each node represents a transaction and edges represent transaction flows between them.

Transactions are labeled as:

* **licit**
* **illicit**
* **unknown**

Dataset characteristics:

| Property                 | Value    |
| ------------------------ | -------- |
| Number of transactions   | ~200,000 |
| Number of edges          | ~230,000 |
| Features per transaction | 166      |
| Time steps               | 49       |

The dataset is commonly used in academic research on cryptocurrency fraud and financial crime detection.

---

## Project Structure (Current)

```
.
- README.md
- notebooks
- 01_elliptic_bitcoin_fraud_eda.ipynb
- 02_baseline_models.ipynb
- experiments
-- results.md
```

This first stage focuses on understanding the dataset before building models.

Future commits will introduce:

* baseline machine learning models
* graph-based feature engineering
* Graph Neural Network architectures
* model evaluation and comparison

---

## Exploratory Data Analysis

The EDA notebook investigates several aspects of the dataset:

### 1. Dataset Structure

* loading and merging transaction features, labels, and graph edges
* inspecting dataset dimensions and feature structure

### 2. Label Distribution

Fraud datasets typically suffer from **extreme class imbalance**.

Initial analysis shows that illicit transactions represent only a small fraction of all transactions.

### 3. Feature Exploration

The dataset contains **166 engineered transaction features**, including statistics derived from transaction histories and neighborhood activity.

The notebook explores:

* feature distributions
* summary statistics
* correlation structure

### 4. Dimensionality Reduction

Principal Component Analysis (PCA) is used to visualize the feature space and explore whether illicit transactions exhibit separable patterns.

### 5. Temporal Dynamics

Transactions occur across **49 discrete timesteps**.

EDA examines:

* transaction volume over time
* fraud activity across time windows

### 6. Graph Structure

Bitcoin transactions naturally form a **network structure**.

The notebook constructs the transaction graph and analyzes:

* node degree distribution
* connectivity patterns
* clustering characteristics

### 7. Fraud Connectivity Patterns

Fraud transactions are examined in the context of the transaction network to investigate whether they exhibit distinctive structural properties.

### 8. Baseline Modeling Sanity Check

A simple **Random Forest classifier** is trained on labeled transactions to verify that the engineered features contain predictive signal before applying more advanced graph-based models.

---

## Tools and Libraries

This analysis uses the following Python libraries:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* networkx

Future stages of the project will incorporate:

* PyTorch
* PyTorch Geometric
* graph neural network architectures

---

## Next Steps

The next stages of the project will focus on building predictive models for fraud detection:

1. Baseline ML models (logistic regression, random forest)
2. Graph feature engineering
3. Graph Neural Network models
4. Evaluation and comparison with traditional models

The goal is to investigate whether **graph-based approaches outperform traditional tabular models for fraud detection**.

---

## Motivation

Fraud detection in financial networks often involves identifying patterns of coordinated behavior across many accounts and transactions. Graph-based machine learning methods are particularly well-suited for capturing these relational structures.

This project explores how **network structure and transaction features together can improve fraud detection performance**.

---
## Baseline Models

After exploratory analysis, we trained simple predictive models on the labeled transactions:

- **Logistic Regression**  
- **Random Forest**  
- **Gradient Boosted Trees**

Metrics were computed on a held-out test set, and the results are logged in `experiments/results.md`.

| Model | F1 Score |
|-------|----------|
| Logistic Regression | 0.774 |
| Random Forest | 0.934 |
| Gradient Boosted Trees | 0.921 |

Next steps:
- Incorporate graph-based features (degree, centrality, connectivity)
- Build a Graph Neural Network for improved fraud detection