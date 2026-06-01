# Food Nutrition Clustering

A machine learning project that groups food items based on their nutritional profiles using K-Means clustering.

## About
This project applies unsupervised learning (K-Means) to cluster foods by nutrients like
calories, protein, fat, carbs, and fiber per 100g. SMOTE is used to balance food categories
before clustering, and PCA is used to visualize the clusters.

## Files
- `Good_Clustering.ipynb` — Main notebook with EDA, clustering, and visualizations

## Dataset
Download `nutrients4.csv` from:
[Kaggle - Nutritional Facts for most common foods](https://www.kaggle.com/datasets/niharika41298/nutrition-details-for-most-common-foods)

## Tools Used
- Python, Pandas, NumPy
- Scikit-learn (KMeans, PCA, StandardScaler)
- Imbalanced-learn (SMOTE)
- Matplotlib, Seaborn

## Key Steps
1. Data cleaning and feature engineering (nutrients per 100g)
2. Class balancing using SMOTE
3. Elbow method to find optimal number of clusters
4. K-Means clustering (k=6)
5. PCA visualization of clusters
