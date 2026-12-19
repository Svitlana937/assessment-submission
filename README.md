# Applied Statistics: Exploring the Iris Dataset

This project explores the classic Iris flower dataset using Python, pandas,
Seaborn, Matplotlib, NumPy, and SciPy. The accompanying notebook analyzes petal
length distributions and the relationship between petal length and petal width.

## Project goals

- Load and export the Iris dataset.
- Compare petal-length distributions for all flowers and for each species.
- Calculate and interpret descriptive statistics.
- Measure the correlation between petal length and petal width.
- Visualize distributions and linear relationships.
- Compare species using pairwise t-tests and one-way ANOVA.

## Dataset

The data contains 150 observations: 50 each of **setosa**, **versicolor**, and
**virginica**. It includes four numeric measurements:

| Column | Description |
| --- | --- |
| `sepal_length` | Sepal length in centimeters |
| `sepal_width` | Sepal width in centimeters |
| `petal_length` | Petal length in centimeters |
| `petal_width` | Petal width in centimeters |
| `species` | Iris species |

The notebook loads the dataset through `seaborn.load_dataset('iris')` and exports
a local copy to `data/iris.csv`.

## Getting started

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2. Install the dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebook problems.ipynb
```

## Notebook overview

### Problem 1: Exploring petal length

The notebook plots petal-length histograms, calculates the overall mean and
standard deviation, overlays a normal distribution, and repeats the distribution
analysis separately for each species.

For petal length across the full dataset:

- Mean: approximately 3.758 cm
- Standard deviation: approximately 1.765 cm

Setosa has the smallest, least variable petal lengths, while virginica has the
largest average petal length. These differences provide a clear starting point
for separating the species using petal measurements.

| Species | Count | Mean (cm) | Standard deviation (cm) | Minimum (cm) | Maximum (cm) |
| --- | ---: | ---: | ---: | ---: | ---: |
| setosa | 50 | 1.462 | 0.174 | 1.0 | 1.9 |
| versicolor | 50 | 4.260 | 0.470 | 3.0 | 5.1 |
| virginica | 50 | 5.552 | 0.552 | 4.5 | 6.9 |

The overall histogram has two peaks because it combines three differently sized
groups. Its normal curve is therefore a poor fit for the mixed dataset. The
within-species histograms are more bell-shaped and provide a better normal
approximation.

### Problem 2: Correlation between petal length and petal width

Pearson's correlation coefficient measures the strength and direction of a linear
relationship. A value near 1 indicates a strong positive relationship.

- All flowers: **r = 0.963**
- All flowers p-value: **4.675e-86**

Across all species, petal length and petal width have a strong positive
correlation. Within each species, the correlation is weaker and varies; the
strong overall result is influenced by the difference in sizes between species.

| Species | r | p-value |
| --- | ---: | ---: |
| setosa | 0.332 | 0.01864 |
| versicolor | 0.787 | 1.272e-11 |
| virginica | 0.322 | 0.02254 |

### Problem 3: Comparing species with t-tests and ANOVA

Independent-samples t-tests compare each pair of species in petal length and
petal width at `alpha = 0.05`. All six pairwise tests reject the null hypothesis:
setosa, versicolor, and virginica differ from one another in both measurements.
The mean measurements illustrate the differences:

| Species | Mean petal length (cm) | Mean petal width (cm) |
| --- | --- | --- |
| setosa | 1.46 | 0.25 |
| versicolor | 4.26 | 1.33 |
| virginica | 5.55 | 2.03 |

| Measurement | Species pair | t statistic | p-value | Reject H0? |
| --- | --- | ---: | ---: | --- |
| Petal length | setosa vs versicolor | -39.493 | 5.405e-62 | Yes |
| Petal length | setosa vs virginica | -49.986 | 1.505e-71 | Yes |
| Petal length | versicolor vs virginica | -12.604 | 3.179e-22 | Yes |
| Petal width | setosa vs versicolor | -34.080 | 3.831e-56 | Yes |
| Petal width | setosa vs virginica | -42.786 | 3.230e-65 | Yes |
| Petal width | versicolor vs virginica | -14.625 | 2.230e-26 | Yes |

One-way ANOVA tests whether at least one species mean differs:

- Petal length: **F = 1180.161**, **p = 2.86e-91**
- Petal width: **F = 960.007**, **p = 4.17e-85**

Both ANOVA tests reject the null hypothesis. ANOVA identifies that at least one
species mean differs, while the pairwise t-tests identify which species pairs
are different.

With three t-tests at `alpha = 0.05`, the family-wise error rate is approximately
**0.143**, rather than 0.05. ANOVA compares all three groups in one test and
keeps the significance level at 5% for this overall comparison.

The pairwise tests suggest that all three species pairs differ, but the exact
increase in false-positive risk depends on how the comparisons are related.
ANOVA answers the overall question first: here, it shows evidence of differences
in both petal length and petal width, while the pairwise t-tests show which pairs
appear to differ.

Reference: [One-way analysis of variance](https://en.wikipedia.org/wiki/One-way_analysis_of_variance)

## Repository files

- `problems.ipynb` — analysis, plots, calculations, and interpretations
- `data/iris.csv` — local CSV export of the Iris dataset
- `iris_dataset.csv` — additional CSV copy of the dataset
- `requirements.txt` — Python package dependencies
- `README.md` — project documentation
