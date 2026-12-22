# Cancer Detection Capstone

**Supervised, Neural and Unsupervised Machine Learning for Breast Tumour Classification**

This project classifies breast tumour measurements as **benign** or **malignant**. It compares three supervised models and uses K-Means to explore natural groupings in the data.

> **Disclaimer:** This is an educational project. It is not a clinically validated diagnostic tool and must not be used to make medical decisions.

![Project infographic](images/infographic.png)

## Highlights

- **Best model:** Logistic Regression
- **Test accuracy:** 97.37%
- **Malignant recall:** 95.24%
- **ROC AUC:** 0.997
- **K-Means silhouette score:** 0.329

## Dataset

[Breast Cancer Wisconsin (Diagnostic)](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html), loaded through scikit-learn.

| Property | Value |
|---|---|
| Samples | 569 |
| Original features | 30 numerical |
| Classes | Benign, malignant |
| Test set | 114 samples (72 benign, 42 malignant) |

The features describe cell nuclei in digitised images of fine-needle aspirates. Ten characteristics (radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry and fractal dimension) are each recorded as a mean, standard error and worst value.

**Label encoding:** scikit-learn uses `0 = malignant, 1 = benign`. This project remaps them to `0 = benign, 1 = malignant`, so malignant is the positive class.

## Workflow

1. **Data understanding:** inspect shape, data types, summary statistics, class distribution, missing values and outliers.
2. **Exploration and preparation:** histograms, boxplots, correlation heatmap, feature scaling and PCA.
3. **Model development:** stratified train/test split and training of the supervised models. K-Means is fitted without diagnosis labels.
4. **Evaluation:** compare models and recommend one.

![Block diagram](images/block_diagram.png)

<details>
<summary>Detailed flowchart</summary>

![Project flowchart](images/flowchart.png)

</details>

## Models

| Model | Type | Role |
|---|---|---|
| Logistic Regression | Supervised | Interpretable baseline with probability outputs |
| Gaussian Naive Bayes | Supervised | Fast probabilistic comparison; assumes independent features |
| MLP | Supervised neural network | Learns non-linear relationships |
| K-Means | Unsupervised | Groups samples without using labels |

## Results

| Metric | Logistic Regression | Naive Bayes | MLP |
|---|---|---|---|
| Accuracy | **97.37%** | ~93% | ~95% |
| Precision (malignant) | **0.98** | 0.93 | 0.95 |
| Recall (malignant) | **0.95** | 0.88 | 0.90 |
| F1-score (malignant) | **0.96** | 0.90 | 0.93 |
| ROC AUC | 0.997 | Not reported | Not reported |

The Logistic Regression figures correspond to 3 errors in 114 test samples: 2 missed malignant cases and 1 false alarm.

### Clustering

K-Means achieved a silhouette score of **0.329**, which suggests some cluster structure but imperfect separation. This is not an accuracy measure. PCA is used to visualise the clusters in two dimensions.

## Getting Started

The project was built in Google Colab. To run it locally:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn notebook
```

Load the data with the project's label encoding:

```python
from sklearn.datasets import load_breast_cancer

data = load_breast_cancer(as_frame=True)
X = data.data
y = 1 - data.target  # 0 = benign, 1 = malignant
```

## Limitations

- The dataset is small and may not represent real hospital populations.
- Many features are strongly correlated.
- Results depend on the chosen train/test split and hyperparameters.
- One test score cannot establish clinical safety.

## Recommendation and Future Work

Logistic Regression is the leading candidate for further research. Before any clinical use it would need:

- external validation on larger, representative datasets
- bias assessment and probability calibration
- decision-threshold and false-negative analysis
- workflow and prospective testing with clinician oversight
- regulatory approval

Ensemble methods are also worth exploring.

## Poster

![Project poster](images/poster.png)
