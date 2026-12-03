# Iris_EDA
## Project Overview
Link; https://roadmap.sh/projects/exploring-iris-dataset

I performed Exploratory Data Analysis (EDA) on the famous Iris dataset using Python.

The Iris dataset contains measurements of three flower species:

- Setosa
- Versicolor
- Virginica

The main objective of this project was to explore the dataset, understand the distribution of numerical features, analyse relationships between variables, and identify the differences between the three flower species using statistical analysis and visualisations.

## Dataset Information

**Dataset:** Iris Dataset

**Source:** Seaborn Built-in Dataset

The dataset contains 150 observations and 5 columns.

### Features

| Column | Description |
|---|---|
| sepal_length | Sepal length in cm |
| sepal_width | Sepal width in cm |
| petal_length | Petal length in cm |
| petal_width | Petal width in cm |
| species | Iris flower species |

### Species

- Setosa
- Versicolor
- Virginica

## Technologies Used

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Jupyter Notebook

## Project Workflow

### 1. Importing Libraries

Imported the required libraries for data manipulation, statistical analysis, and visualisation.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### 2. Loading the Dataset

Loaded the Iris dataset directly from Seaborn.

```python
df = sns.load_dataset('iris')
```

Displayed the first five records:

```python
df.head()
```

### 3. Understanding the Dataset

Explored the dataset using:

```python
df.shape
df.info()
df.describe()
df.isnull().sum()
```

**Observations:**

- Total records: 150
- Total columns: 5
- Numerical columns: 4
- Categorical columns: 1
- Missing values: 0

The dataset was clean and did not require additional data cleaning.

### 4. Species Distribution Analysis

Checked the number of records belonging to each species.

```python
df['species'].value_counts()
```

**Results:**

| Species | Count |
|---|---:|
| Setosa | 50 |
| Versicolor | 50 |
| Virginica | 50 |

Created a count plot to visualise the distribution.

```python
sns.countplot(data=df, x='species')
```

**Observation:** The dataset is balanced, with 50 records for each species.

### 5. Histogram Analysis

Created histograms for all numerical features to understand their distributions.

```python
df.hist(figsize=(12, 8), bins=15)

plt.suptitle('Distribution of Iris Features')
plt.tight_layout()

plt.show()
```

Analysed the distribution of:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### 6. Box Plot Analysis

Created box plots for all numerical features to understand their spread, median, and potential outliers.

```python
plt.figure(figsize=(12, 8))

for i, col in enumerate(df.select_dtypes(include='number').columns, 1):
    plt.subplot(2, 2, i)
    sns.boxplot(y=df[col])
    plt.title(f'Box Plot of {col}')

plt.tight_layout()
plt.show()
```

Also compared numerical features across the three species.

```python
plt.figure(figsize=(12, 8))

for i, col in enumerate(df.select_dtypes(include='number').columns, 1):
    plt.subplot(2, 2, i)
    sns.boxplot(data=df, x='species', y=col)
    plt.title(f'{col} by Species')

plt.tight_layout()
plt.show()
```

This helped understand how the measurements vary between Setosa, Versicolor, and Virginica.

### 7. Pairplot Analysis

Created a pairplot to visualise relationships between all numerical features.

```python
sns.pairplot(df, hue='species')

plt.show()
```

The pairplot helped identify:

- Relationships between sepal and petal measurements.
- Clustering patterns among the three species.
- Differences in petal dimensions.
- Overlapping regions between Versicolor and Virginica.

**Observation:** Setosa forms a clearly distinguishable cluster, particularly when comparing petal length and petal width.

### 8. Correlation Matrix

Calculated the correlation between numerical features.

```python
correlation = df.select_dtypes(include='number').corr()

correlation
```

Visualised the correlation matrix using a heatmap.

```python
plt.figure(figsize=(8, 6))

sns.heatmap(
    correlation,
    annot=True,
    cmap='coolwarm',
    fmt='.2f'
)

plt.title('Correlation Matrix of Iris Features')

plt.show()
```

**Important correlation results:**

| Feature Pair | Correlation |
|---|---:|
| Petal Length – Petal Width | 0.96 |
| Sepal Length – Petal Length | 0.87 |
| Sepal Length – Petal Width | 0.82 |
| Sepal Width – Petal Length | -0.43 |
| Sepal Width – Petal Width | -0.37 |

**Observation:** Petal length and petal width have the strongest positive linear relationship among the numerical features.

### 9. Species-wise Statistical Analysis

Calculated the mean measurements for each species.

```python
df.groupby('species').mean(numeric_only=True)
```

Calculated median measurements:

```python
df.groupby('species').median(numeric_only=True)
```

Compared average petal length and petal width:

```python
df.groupby('species')[['petal_length', 'petal_width']].mean()
```

**Mean measurements by species:**

| Species | Sepal Length | Sepal Width | Petal Length | Petal Width |
|---|---:|---:|---:|---:|
| Setosa | 5.006 | 3.428 | 1.462 | 0.246 |
| Versicolor | 5.936 | 2.770 | 4.260 | 1.326 |
| Virginica | 6.588 | 2.974 | 5.552 | 2.026 |

## Key Findings

Based on the exploratory analysis:

1. The dataset contains 150 records, equally distributed among the three species.
2. There are no missing values in the dataset.
3. Setosa has the smallest average petal length and petal width.
4. Virginica has the largest average sepal length, petal length, and petal width.
5. Petal length and petal width have a strong positive correlation of approximately 0.96.
6. Sepal width has a negative correlation with petal length and petal width.
7. Setosa is clearly distinguishable from the other species using petal measurements.
8. Versicolor and Virginica have some overlapping measurements.

## Visualisations Created

1. Species Distribution Count Plot
2. Histograms of Numerical Features
3. Box Plots of Numerical Features
4. Species-wise Box Plots
5. Pairplot of All Numerical Features
6. Correlation Heatmap

## How to Run the Project

1. Clone the repository:

```bash
git clone <your-repository-link>
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Iris_Analysis.ipynb` and run the cells.

**Note:** The dataset is loaded directly through Seaborn, so a separate dataset download is not required.

## What I Learned

Through this project, I gained practical experience in:

- Performing Exploratory Data Analysis using Pandas.
- Analysing categorical variable distributions.
- Understanding numerical feature distributions using histograms.
- Identifying potential outliers using box plots.
- Exploring relationships between multiple variables using pairplots.
- Calculating and interpreting correlation coefficients.
- Creating heatmaps using Seaborn.
- Comparing statistical measurements across different categories.
- Identifying patterns that help distinguish different classes.

## Conclusion

This project helped me understand how Exploratory Data Analysis can reveal patterns, relationships, and differences within a dataset.

By using Pandas, Seaborn, and Matplotlib, I explored the Iris dataset through statistical summaries and visualisations.

One of the key observations was that petal measurements are particularly useful for distinguishing the three Iris species.

This project strengthened my understanding of data distributions, correlation analysis, and visual storytelling.
