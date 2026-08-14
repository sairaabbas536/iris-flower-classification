# Iris Flower Classification 🌸

A Machine Learning project that classifies Iris flowers into three species — **Setosa**, **Versicolor**, and **Virginica** — based on their physical measurements (sepal length, sepal width, petal length, petal width).

## 📌 Objective
Train and compare multiple classification models to accurately predict the species of an Iris flower from its measurements.

## 🛠️ Tech Stack
- Python
- scikit-learn
- pandas
- matplotlib & seaborn
- Google Colab / Jupyter Notebook

## 📊 Dataset
The built-in **Iris dataset** from `sklearn.datasets` was used — no external download required.
- 150 samples
- 4 features (sepal length, sepal width, petal length, petal width)
- 3 balanced classes (50 samples each)

## 🔍 What's Included
- Exploratory Data Analysis (EDA): shape, data types, null value check, descriptive statistics
- Visualizations: pairplot and box plots to compare feature distributions across species
- Feature selection discussion: identifying the most discriminative features
- 80/20 train-test split
- 4 trained classifiers:
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Decision Tree
  - Random Forest
- Model evaluation using accuracy score, confusion matrix, and classification report (precision, recall, F1-score)
- Best-performing model identified with justification

## 📈 Key Findings
- **Petal length** and **petal width** are the most discriminative features — they separate the three species almost perfectly, especially Setosa.
- **Sepal width** is the least useful feature, showing significant overlap across species.
- All models achieved high accuracy on this dataset due to its clean, well-separated nature.

## ▶️ How to Run
1. Open `iris_classification.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Click **Runtime → Run all**
3. All outputs, graphs, and evaluation metrics will be generated automatically

## 📁 Files
- `iris_classification.ipynb` — Full notebook with code, visualizations, and analysis

## Author
[Saira Abbas]
