# Dimensionality Reduction — Chapter Four Assignment

**Course:** Fundamentals of Machine Learning (Wollo University)  
**Topic:** Dimensionality Reduction (Feature Selection & Feature Extraction)

## Overview

This repository contains the complete theoretical report and runnable Python demonstrations for the Chapter Four assignment on **Dimensionality Reduction**. It covers:

1. **Definition, Objectives, Advantages, and Disadvantages** of Dimensionality Reduction
2. **How Dimensionality Reduction Works** (Feature Selection vs. Feature Extraction and leakage-safe workflow)
3. **Feature Selection Techniques** (Filter, Wrapper, and Embedded methods)
4. **Six Feature Extraction Algorithms**:
   - **PCA** (Principal Component Analysis) — unsupervised linear variance maximization
   - **LDA** (Linear Discriminant Analysis) — supervised linear class separation
   - **t-SNE** (t-Distributed Stochastic Neighbor Embedding) — unsupervised nonlinear local-structure visualization
   - **UMAP** (Uniform Manifold Approximation and Projection) — unsupervised nonlinear manifold visualization
   - **Autoencoder** — neural network compression and reconstruction
   - **ICA** (Independent Component Analysis) — unsupervised statistical source separation

All code demonstrations use the **Breast Cancer Wisconsin** dataset (`sklearn.datasets.load_breast_cancer`, 569 samples, 30 numerical features, 2 target classes).

## Repository Structure

```text
dimensionality-reduction-assignment/
│
├── README.md
│
├── report/
│   └── dimensionality_reduction_report.pdf
│
├── notebooks/
│   ├── 01_feature_selection.ipynb
│   ├── 02_pca.ipynb
│   ├── 03_lda.ipynb
│   ├── 04_tsne.ipynb
│   ├── 05_umap.ipynb
│   ├── 06_autoencoder.ipynb
│   └── 07_ica.ipynb
│
└── requirements.txt
```

## Setup & Execution

1. Install the required dependencies:

```bash
pip install -r requirements.txt
```

2. Open and run the notebooks in `notebooks/` using JupyterLab, Jupyter Notebook, or VS Code.

## Key Methodological Notes

- **Supervised vs. Unsupervised:** PCA, t-SNE, UMAP, and ICA are fitted without class labels (`y` is used only for coloring plots). **LDA is supervised** and uses class labels `y` during fitting, producing at most `C - 1` components (`1` component for a 2-class problem).
- **Preventing Data Leakage:** In predictive modeling pipelines, scalers, feature selectors, and dimensionality reduction transformers must be fitted on training data only before transforming test data (as demonstrated in `06_autoencoder.ipynb`).
- **Visualization Caution:** t-SNE and UMAP are nonlinear embeddings primarily suited for exploratory visualization; inter-cluster distances and cluster sizes should not be over-interpreted as global metrics.
