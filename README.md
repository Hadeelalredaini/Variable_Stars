# Variable Stars: Clustering Variable Stars in Gaia DR3

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Notebook](https://img.shields.io/badge/Jupyter-Colab%20ready-orange)
![Data](https://img.shields.io/badge/Data-Gaia%20DR3-purple)

Course project for **AI331 Machine Learning**, College of Computer Science and Engineering in Yanbu, Taibah University.
Supervised by **Dr. Rasha Elagamy**.

**Team:** Raghad Alsobhi, Hadeel Alredaini, Layan Alghamdi

---

## Table of contents

1. [Overview](#overview)
2. [Why this problem?](#why-this-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Results](#results)
6. [Interactive application](#interactive-application)
7. [Repository contents](#repository-contents)
8. [How to run](#how-to-run)
9. [Notebook structure](#notebook-structure)
10. [Limitations](#limitations)
11. [Credits](#credits)

---

## Overview

Gaia DR3 measures how the brightness of millions of stars changes over time. Labelling every star by hand is impossible at that scale, so this project asks:

> **Can a model find star types without being told them?**

We group variable stars using **unsupervised learning**, based only on their variability statistics, colour and brightness. Then we check whether the groups we found match the known Gaia star classes.

**What the project does, in short:**

- Downloads and cleans variable-star data from Gaia DR3
- Builds 26 features describing how each star's brightness changes, plus its colour and absolute magnitude
- Compares three clustering algorithms: **K-Means**, **Gaussian Mixture Model (GMM)** and **HDBSCAN**
- Evaluates them with internal metrics, agreement with Gaia's own classes, and stability across random seeds
- Explains what makes each cluster different
- Provides an interactive app where you can explore the clusters and analyse a star of your own

## Why this problem?

A variable star is a star whose brightness changes over time. The way it changes tells us what kind of star it is. For example, an eclipsing binary dims regularly when one star passes in front of the other, while a sun-like star dims slightly as spots on its surface rotate in and out of view.

Gaia observes a huge number of these stars, and only a part of them have an official class. Clustering can help to:

- Find groups of similar stars without needing labels
- Check whether the known classes really look different in the data
- Point out stars that sit between groups and may deserve a closer look

## Dataset

| Item | Value |
|------|-------|
| Source | Gaia DR3 (European Space Agency), variability and astrometry tables |
| Stars after download | 18,085 |
| Stars after cleaning | **4,499** |
| Features used | **26** (from 35 candidates) |
| Reference labels | Gaia's own variable-star classes, used **only** to evaluate and interpret, never as input features |

**Cleaning filters:**

- `RUWE < 1.4` for reliable astrometry (this also removes many binaries)
- `G < 19`, to drop very faint stars
- More than 24 observations in each of the G, BP and RP bands
- Stars inside a selected region of the colour-magnitude diagram (CMD)
- Features with too many missing values are dropped

The notebook prints a step-by-step "cleaning funnel" so you can see how many stars each filter removes.

## Methodology

```
Download  ->  Clean  ->  Features  ->  Models  ->  Evaluation  ->  Interpretation  ->  App
```

**1. Feature engineering**

- Light-curve statistics in the G, BP and RP bands (range, standard deviation, median, outlier measures, and more)
- Colour (BP - RP) and absolute G magnitude
- Heavily skewed features go through a **signed-log transform**
- Highly correlated features are removed (correlation above 0.95), which reduces 35 features to 26
- Features are **standardised** and extreme values are **clipped**

**2. Choosing the number of clusters (K)**

- K-Means inertia (elbow method)
- Silhouette score
- GMM BIC
- Side-by-side comparison of candidate K values

**3. Models**

| Model | Idea |
|-------|------|
| K-Means | Baseline. Splits stars into K compact groups. |
| GMM | Probabilistic clustering. Each star gets a probability for each group. |
| HDBSCAN | Finds dense groups and labels sparse stars as noise. |

All models are evaluated on the **same cleaned feature set** so the comparison is fair.

**4. Evaluation**

- **Internal:** Silhouette score
- **External:** ARI and NMI against the Gaia reference classes
- **Stability:** agreement between runs with different random seeds
- **Bootstrap** confidence interval for ARI

**5. Interpretation**

- Cluster profiles (mean standardised feature value per cluster)
- Colour-magnitude diagrams and t-SNE maps coloured by cluster
- Random Forest and permutation importance to see which features define the clusters

## Results

| Model | Clusters | Coverage | Silhouette | ARI | NMI | Stability ARI |
|-------|----------|----------|------------|-----|-----|---------------|
| K-Means | 7 | 100% | 0.185 | 0.461 | 0.525 | 0.992 |
| GMM | 7 | 100% | 0.107 | 0.563 | 0.592 | 0.719 |
| HDBSCAN | 4 | 53.3% | 0.336 | 0.229 | 0.352 | N/A |

**Final model: K-Means.**

- K-Means gave the best balance between agreement with the Gaia classes and reproducibility (stability 0.992).
- GMM had the highest ARI (0.563), but it was much less stable (0.719).
- HDBSCAN had the best silhouette score (0.336), but it labelled **46.7% of the stars as noise**, so it covers only about half of the data.

**Takeaway:** a model with a high score on one metric is not always the most useful one. Comparing several metrics gave a much clearer picture than any single number.

**Sanity checks we ran:**

- Random labels give ARI close to 0, while K-Means gives 0.461 on the real labels
- A Random Forest can predict the K-Means clusters from the features with high cross-validated accuracy, which means the clusters are consistent and not random
- Top features that define the clusters are skewness features, colour (RP, G) and amplitude (MAD)

## Interactive application

The notebook ends with two small apps built on the trained model:

- **Gradio app:** explore the clusters and analyse a star by entering its values
- **Streamlit app:** a themed version with NASA images, which can be opened through a public link

For a new star, the app assigns it to a cluster, shows the most common Gaia class in that cluster, and shows the share of each Gaia class among the labelled stars in that cluster.

> The app images come from NASA's image library and are credited in the app.

## Repository contents

This repository contains the project notebook (data cleaning, features, models, evaluation and the apps), the Gaia DR3 sample file used by the notebook, and this README. The files were added to the repository by Hadeel Alredaini.

Running the notebook also creates:

- `figures/`: all the plots
- `models/`: the saved pipeline and model, so it can be reused
- `star_app/` and `star_images/`: files for the Streamlit app

## How to run

**Option 1: Google Colab (recommended)**

1. Open the notebook in [Google Colab](https://colab.research.google.com/) (File, then Open notebook, then GitHub tab).
2. Upload the dataset CSV file to the Colab file panel, next to the notebook.
3. Run the cells from top to bottom. The first cell installs the needed packages.

**Option 2: Jupyter locally**

```bash
git clone https://github.com/Hadeelalredaini/Variable_Stars.git
cd Variable_Stars
pip install astroquery gradio joblib numpy pandas "scikit-learn>=1.3" matplotlib streamlit
jupyter notebook
```

**Notes:**

- If the dataset file is in the same folder and its name matches `DATA_FILE` in the configuration cell (`gaia_valley_sample.csv` by default), the notebook loads it and **does not need to download anything**. If your file has a different name, change `DATA_FILE`.
- To download fresh data from Gaia instead, set `FORCE_DOWNLOAD = True` in the configuration cell. Gaia may ask for a free account login for higher quotas.
- All settings (thresholds, K, random seed) are in one configuration cell near the top, so you can change them in one place.
- The random seed is fixed (`SEED = 42`) so results can be reproduced.

## Notebook structure

| # | Section |
|---|---------|
| 1 | Library imports |
| 2 | Global configuration |
| 3 | Gaia data loading and query |
| 4 | Data cleaning funnel |
| 5 | Reference class labels |
| 6 | Exploratory data analysis |
| 7 | Feature engineering |
| 8 | Hyperparameter tuning (selecting K) |
| 9 | Candidate K comparisons |
| 10 | Model training (K-Means, GMM, HDBSCAN) |
| 11 | Model evaluation and stability |
| 12 | Clusters vs. Gaia reference classes |
| 13 | Cluster profiles |
| 14 | Dimensionality reduction and visualisation |
| 15 | Feature importance analysis |
| 16 | Pipeline serialisation |
| 17 | Gradio application |
| 18 | Streamlit application deployment |

## Limitations

- Gaia labels cover only part of the stars (about 61.8%), so agreement with the reference classes is measured on that part only.
- K = 7 was chosen partly because it matches the number of Gaia classes, not only from the elbow method.
- The `RUWE < 1.4` filter removes many binary stars, which affects what kinds of stars remain.
- HDBSCAN leaves almost half of the stars as noise.
- The results are **exploratory**, not independently verified classifications.

## Credits

- **Data:** [Gaia DR3](https://www.cosmos.esa.int/web/gaia/dr3), European Space Agency (ESA) / Gaia DPAC.
- **Method based on:** Ranaivomanana et al. (2025), unsupervised variability detection with Gaia DR3 ([arXiv 2510.23776](https://arxiv.org/abs/2510.23776)).
- **Libraries:** scikit-learn (including its HDBSCAN), pandas, NumPy, Matplotlib, Gradio, Streamlit, Astroquery.
- **Images in the app:** NASA image library.
- **Supervision:** Dr. Rasha Elagamy, Taibah University.
