# K-Nearest Neighbors (KNN) Classification

A machine learning classification project implementing the **K-Nearest Neighbors (KNN)** algorithm on the **Wine Dataset** using Scikit-learn.

The project includes data preprocessing, model training, prediction, performance evaluation, and comparison of different K values and distance metrics.

---

## 📌 Project Overview

K-Nearest Neighbors (KNN) is a supervised machine learning algorithm that classifies data points based on the similarity of their nearest neighbors.

In this project, KNN is used to classify wine samples into different classes based on their chemical properties.

---

## 📂 Dataset

The project uses the built-in **Wine Dataset** provided by Scikit-learn.

### Dataset Features

The dataset contains chemical measurements of wines:

- Alcohol
- Malic Acid
- Ash
- Alcalinity of Ash
- Magnesium
- Total Phenols
- Flavanoids
- Nonflavanoid Phenols
- Proanthocyanins
- Color Intensity
- Hue
- OD280/OD315
- Proline

### Target

The target variable represents three different wine classes:

- Class 0
- Class 1
- Class 2

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔍 Project Workflow

### 1. Import Libraries

Required machine learning and visualization libraries are imported.

---

### 2. Data Loading

The Wine dataset is loaded using Scikit-learn:

```python
load_wine(as_frame=True)
```

The dataset is converted into a Pandas DataFrame for analysis.

---

### 3. Exploratory Data Analysis (EDA)

Performed:

- Dataset information check
- Statistical summary
- Target class distribution visualization

---

### 4. Data Preparation

Features and target variables are separated:

- `X` → Input features
- `y` → Target labels

The dataset is split into:

- Training set: 80%
- Testing set: 20%

using stratified sampling.

---

## ⚙️ Model Implementation

A Scikit-learn Pipeline is used:

### Pipeline Steps:

1. Feature Scaling

```python
StandardScaler()
```

2. KNN Classifier

```python
KNeighborsClassifier()
```

Example configuration:

```python
KNeighborsClassifier(
    n_neighbors=15,
    metric="minkowski",
    p=2
)
```

---

## 📊 Model Evaluation

The model performance is evaluated using:

### Accuracy Score

Measures the overall correctness of predictions.

### Confusion Matrix

Shows correct and incorrect classifications.

### Classification Report

Includes:

- Precision
- Recall
- F1-score

---

## 🔎 Hyperparameter Experiment

Different values of `k` are tested:

```
k = 5 to 29
```

The project compares KNN performance using:

### Minkowski Distance (p = 2)

Equivalent to:

```
Euclidean Distance
```

### Minkowski Distance (p = 1)

Equivalent to:

```
Manhattan Distance
```

Performance metrics compared:

- Accuracy
- Precision
- Recall

---

## 📈 Results

The notebook evaluates how changing:

- Number of neighbors (`k`)
- Distance metric (`p=1` / `p=2`)

affects the classification performance.

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/KNN-Classification.git
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Run Notebook

```bash
jupyter notebook KNN.ipynb
```

---

## 📁 Project Structure

```
KNN-Classification/
│
├── KNN.ipynb
├── README.md
└── requirements.txt
```

---

## 🧠 Key Concepts Learned

- Supervised Learning
- Classification Algorithms
- K-Nearest Neighbors
- Feature Scaling
- Model Evaluation Metrics
- Hyperparameter Tuning
- Distance Metrics

---

## 👨‍💻 Author

**Afnan Rafid Tamim**

- GitHub: https://github.com/Afnan-Rafid
- Portfolio: https://afnan-rafid.vercel.app

---

⭐ If you find this project useful, consider giving it a star!
