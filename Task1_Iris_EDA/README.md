# Task 1: Exploring and Visualizing the Iris Dataset

## 📌 Project Objective
The goal of this project is to learn how to load, inspect, and visualize a simple dataset to understand data trends, feature correlations, and value distributions using Python.

## 📊 Dataset Used
- **Dataset Name:** Iris Dataset
- **Source:** Loaded directly via the `seaborn` library.
- **Attributes:** Sepal Length, Sepal Width, Petal Length, Petal Width, and Species (Setosa, Versicolor, Virginica).

## 🛠️ Data Exploration & Key Insights
1. **Dataset Structure:** The dataset contains 150 rows and 5 columns with zero missing values.
2. **Pairplot Analysis:** Species *Setosa* forms a completely distinct and isolated cluster, making it easily separable from *Versicolor* and *Virginica*, especially based on Petal Length and Petal Width.
3. **Value Distribution (Histograms):** Petal measurements show clear separation between species, while Sepal measurements show overlapping distributions.
4. **Outlier Detection (Box Plots):** Minor outliers were identified in the *Sepal Width* feature for the *Virginica* species.

## ⚙️ Technologies Used
- Python 3
- Jupyter Notebook
- Pandas (Data Inspection)
- Matplotlib & Seaborn (Advanced Data Visualization)