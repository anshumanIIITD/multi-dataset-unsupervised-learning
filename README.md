# Multi-Dataset Unsupervised Learning: Clustering & Representation Analysis

An individual Machine Learning project exploring unsupervised learning techniques across numerical, geographical, and textual datasets. The project implements and compares K-Means, Gaussian Mixture Models (GMM), and DBSCAN, along with dimensionality reduction and quantitative clustering evaluation.

## Project Overview

The objective is to understand how different clustering algorithms behave across different types of data, how model parameters affect clustering results, and how dimensionality reduction influences cluster quality.

The project consists of three major experiments:

### 1. Palmer Penguins: K-Means and Gaussian Mixture Models

- Performed exploratory data analysis on four numerical measurements: bill length, bill depth, flipper length, and body mass.
- Handled missing values using median imputation and standardized features using StandardScaler.
- Applied K-Means with different cluster counts and used Silhouette Analysis for model selection.
- Evaluated 20 Gaussian Mixture Model configurations using different component counts and covariance types.
- Applied PCA for two-dimensional cluster visualization.
- Compared the selected clustering models against species labels using Adjusted Rand Index (ARI) and Normalized Mutual Information (NMI), exclusively for external evaluation.

**Key Results:**
- Selected K-Means configuration: K = 2, Silhouette Score = 0.5307.
- Selected GMM configuration: K = 4, tied covariance.
- GMM achieved ARI = 0.7484 and NMI = 0.8168.

### 2. Spatial Clustering: K-Means and DBSCAN

- Explored 30,555 NYC Airbnb geographical observations using latitude and longitude.
- Applied K-Means clustering to identify broad geographical groupings.
- Used nearest-neighbour distances and a k-distance plot to guide DBSCAN parameter selection.
- Investigated the effect of different epsilon values on cluster formation and noise detection.
- Compared centroid-based clustering with density-based clustering.

**Key Results:**
- DBSCAN parameters: epsilon = 0.003 degrees, min_samples = 10.
- Identified 102 clusters.
- Classified 2,330 observations as noise (approximately 7.63%).
- Evaluated how smaller and larger epsilon values affect cluster formation.

### 3. Text Document Clustering: TF-IDF and Truncated SVD

- Processed a dataset of 2,000 text documents derived from the 20 Newsgroups dataset.
- Converted documents into a 5,000-dimensional TF-IDF feature representation.
- Applied K-Means clustering with four clusters.
- Extracted representative terms from cluster centroids for topic interpretation.
- Used Truncated SVD to reduce dimensionality from 5,000 to 50 features.
- Compared clustering performance before and after dimensionality reduction.

**Key Results:**

| Representation | ARI | NMI |
|---|---:|---:|
| Original TF-IDF | 0.2667 | 0.3990 |
| Truncated SVD (50D) | 0.2979 | 0.4546 |

- TF-IDF representation had approximately 98.97% sparsity.
- The 50-dimensional SVD representation improved both ARI and NMI.
- Experimented with a diagonal-covariance GMM on the reduced text representation.

## Algorithms and Techniques

| Category | Methods |
|---|---|
| Clustering | K-Means, Gaussian Mixture Models, DBSCAN |
| Model Selection | Silhouette Score, AIC, BIC |
| Dimensionality Reduction | PCA, Truncated SVD |
| Text Representation | TF-IDF |
| Preprocessing | Median Imputation, StandardScaler |
| Evaluation | ARI, NMI |
| Visualization | Matplotlib, Cluster Plots, k-Distance Plots |

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── unsupervised_learning_clustering.ipynb
└── figures/
```

## Setup and Execution

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/multi-dataset-unsupervised-learning.git
cd multi-dataset-unsupervised-learning
```

2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Obtain the three CSV files through their authorized data sources:

```text
penguins.csv
airbnb_nyc.csv
newsgroups.csv
```

4. Place the CSV files in the repository root directory, alongside the notebook.

5. Open the Jupyter Notebook:

```bash
jupyter notebook unsupervised_learning_clustering.ipynb
```

6. Execute all cells sequentially to reproduce the preprocessing, clustering experiments, evaluation metrics, tables, and visualizations.

## Key Learnings

- Understanding the differences between centroid-based, probabilistic, and density-based clustering.
- Selecting clustering models using internal validation and information criteria.
- Applying dimensionality reduction to high-dimensional sparse text representations.
- Evaluating unsupervised models using external evaluation metrics.
- Understanding the influence of hyperparameters on cluster formation and noise detection.

## Limitations and Future Improvements

- Explore alternative distance metrics and geographically appropriate coordinate transformations for spatial clustering.
- Experiment with more dimensionality reduction techniques for text data.
- Investigate additional clustering algorithms and parameter optimization strategies.
- Improve cluster interpretation through visualization and feature-level analysis.

---

**Project Type:** Individual Machine Learning Project  
**Domain:** Unsupervised Machine Learning, Data Science, and NLP
