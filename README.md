# WHO-Health-Clustering
Country Clustering Based on Health Indicators Using WHO Data Using Unsupervised Machine Learning
# WHO Health Clustering Project

## Overview
This project applies unsupervised machine learning to group countries based on WHO health indicators.

## Objective
To identify hidden patterns in global health data using clustering algorithms.

## Dataset
World Health Organization (WHO) Global Health Observatory dataset.

## Methods Used
- K-Means Clustering
- Hierarchical Clustering
- DBSCAN
- PCA for dimensionality reduction

## Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Steps
1. Data cleaning and preprocessing
2. Feature scaling
3. PCA transformation
4. Clustering models
5. Evaluation using Silhouette Score

## Results
Countries were grouped into clusters based on health similarities such as life expectancy, mortality rates, and healthcare access.

## How to Run
Open the Jupyter Notebook or Google Colab file and run all cells step by step.
## Instructions to Reproduce Results

### 1. Download or Clone the Repository

Download the project files from GitHub or clone the repository.

### 2. Install Required Libraries

Install the required Python packages:

```bash
pip install -r requirements.txt
```

### 3. Open the Notebook

Open the notebook located in the `notebooks` folder:

```text
notebooks/WHO_Clustering_Project.ipynb
```

### 4. Load the Dataset

Ensure the WHO dataset is located in the `data` folder:

```text
data/who_health_data.csv
```

### 5. Run the Notebook

Run all notebook cells from top to bottom.

The notebook will:
- Load and clean the dataset
- Handle missing values
- Standardize features
- Apply PCA
- Run K-Means clustering
- Run Hierarchical Clustering
- Run DBSCAN clustering
- Evaluate clustering performance
- Generate visualizations

### 6. View Results

Results will be saved in the `results` folder, including:
- Cluster assignments
- Evaluation metrics
- Cluster visualizations

- ## Execution Workflow

1. Import libraries
2. Load WHO dataset
3. Clean and preprocess data
4. Handle missing values
5. Standardize features
6. Apply PCA
7. Train K-Means model
8. Train Hierarchical Clustering model
9. Train DBSCAN model
10. Evaluate clustering quality
11. Save results and visualizations
