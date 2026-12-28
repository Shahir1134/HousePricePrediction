# 🏠 House Price Prediction

A Machine Learning project that predicts residential property prices using **Python and Scikit-learn**. The project explores housing data, performs data preprocessing and feature engineering, and applies regression algorithms to understand the factors influencing property prices.

## 📌 Project Overview

House prices depend on several factors, including property size, number of bedrooms, bathrooms, parking availability, furnishing status, and other amenities.

This project uses machine learning regression techniques to analyze these features and estimate house prices.

The goal is to build a predictive model while understanding the complete machine learning workflow, from data exploration to model evaluation.

## ✨ Key Features

- **Data Preprocessing:** Handles missing values and prepares data for model training.
- **Feature Engineering:** Creates additional features to improve the information available to models.
- **Exploratory Data Analysis:** Studies feature distributions and relationships.
- **Data Visualization:** Uses correlation heatmaps and actual-versus-predicted plots.
- **Regression Models:** Experiments with multiple machine learning algorithms.
- **Model Evaluation:** Evaluates predictions using standard regression metrics.

## 📊 Dataset

The project uses `Housing.csv`, which contains residential property information.

Important features include:

| Feature | Description |
|---|---|
| Area | Total property area |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Stories | Number of floors |
| Mainroad | Main road accessibility |
| Guestroom | Guest room availability |
| Basement | Basement availability |
| Hot Water Heating | Hot water heating availability |
| Air Conditioning | AC availability |
| Parking | Number of parking spaces |
| Prefarea | Preferred area classification |
| Furnishing Status | Furnishing category |
| Price | Target variable |

## ⚙️ Data Preprocessing & Feature Engineering

The following preprocessing techniques are explored:

- Handling missing values.
- Encoding categorical variables.
- Feature scaling.
- Creating additional features.

### Engineered Features

Two additional features are created:

- `total_rooms` = bedrooms + bathrooms
- `area_per_room` = area / total_rooms

These features help represent property size and layout in a different way.

## 🤖 Machine Learning Models

The project explores the following regression algorithms:

1. **Linear Regression** – Establishes a baseline relationship between housing features and prices.
2. **Random Forest Regressor** – Uses an ensemble of decision trees for prediction.
3. **Gradient Boosting Regressor** – Combines multiple weak learners to improve predictive performance.
4. **XGBoost Regressor** – Explores gradient-boosted decision trees for regression.

## 📈 Exploratory Data Analysis

The analysis includes:

- Distribution analysis of housing features.
- Correlation heatmaps.
- Feature importance analysis.
- Actual vs. predicted price visualizations.

## 📏 Model Evaluation

The models are evaluated using standard regression metrics:

| Metric | Purpose |
|---|---|
| R² Score | Measures explained variance |
| MAE | Measures average absolute prediction error |
| MSE | Measures average squared prediction error |
| RMSE | Measures prediction error in the target's original unit |

## 🛠️ Technologies Used

- **Python** – Core programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualizations.
- **Scikit-learn** – Data preprocessing and machine learning.
- **Jupyter Notebook** – Development and experimentation.

## 📂 Project Structure

```text
HousePricePrediction/
│
├── charts/              # Generated visualizations
├── Housing.csv          # Housing dataset
├── analysis.ipynb       # Data analysis and ML experiments
├── summary.pdf          # Project summary
└── README.md            # Project documentation
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Shahir1134/HousePricePrediction.git
```

### 2. Navigate to the Project Directory

```bash
cd HousePricePrediction
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `analysis.ipynb` and run the notebook cells to explore the analysis and model experiments.

## 📚 Key Learnings

Through this project, I explored:

- End-to-end machine learning workflows.
- Exploratory Data Analysis (EDA).
- Data cleaning and preprocessing.
- Categorical feature encoding and scaling.
- Feature engineering.
- Regression algorithms and ensemble learning.
- Model evaluation using regression metrics.
- Visualizing relationships between features and target variables.

## 🔮 Future Improvements

- Perform hyperparameter tuning.
- Experiment with advanced ensemble models.
- Improve feature selection.
- Add more detailed model comparisons.
- Deploy the prediction model through an interactive web application.

---

**Built with Python, Scikit-learn & Machine Learning.**

**Author:** Shahir Ali
