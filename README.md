# House Price Prediction

A Machine Learning project that predicts residential house sale prices using historical housing data. This project applies Linear Regression with Python and Scikit-learn to understand the relationship between numerical property features and house prices.

## Project Overview

House prices depend on several factors, including property size, construction details, quality, and other characteristics.

This project uses the House Prices dataset to build a regression model that estimates residential property sale prices based on available numerical features.

The workflow includes data loading, preprocessing, feature selection, model training, prediction, and performance evaluation.

## Project Objectives

- Analyze historical house price data.
- Understand the relationship between property features and sale prices.
- Perform data preprocessing and handle missing values.
- Build a machine learning regression model.
- Predict house sale prices using Linear Regression.
- Evaluate model performance using Mean Squared Error (MSE).
- Visualize actual and predicted house prices.

## Dataset Description

The project uses the House Prices dataset containing residential property information.

**Dataset Details:**

| Attribute | Description |
|---|---|
| Dataset | House Prices – Advanced Regression Techniques |
| Training Records | 1,460 |
| Total Features | 81 |
| Target Variable | SalePrice |
| Problem Type | Supervised Machine Learning |
| Learning Approach | Regression |

The dataset includes property-related attributes such as:

- Lot Area
- Overall Quality
- Year Built
- Living Area
- Basement Area
- Garage Area
- Number of Bedrooms
- Number of Bathrooms
- Sale Price

**Dataset Source:** [Kaggle – House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

## Machine Learning Workflow

The project follows these steps:

1. **Data Collection:** Load the housing dataset using Pandas.
2. **Data Inspection:** Examine dataset dimensions and available features.
3. **Data Preprocessing:** Select numerical columns and handle missing values using mean imputation.
4. **Feature Selection:** Separate the input features from the target variable, `SalePrice`.
5. **Data Splitting:** Divide the dataset into training and testing sets.
6. **Model Training:** Train a Linear Regression model using Scikit-learn.
7. **Prediction:** Generate house price predictions using the trained model.
8. **Evaluation:** Calculate Mean Squared Error to measure prediction error.
9. **Visualization:** Compare actual and predicted sale prices using a scatter plot.

## Data Preprocessing

The notebook performs the following preprocessing operations:

- Loads the training dataset using Pandas.
- Selects numerical columns using NumPy and Pandas.
- Handles missing numerical values by replacing them with column means.
- Separates `SalePrice` as the target variable.
- Uses the remaining numerical columns as input features.

**Note:** Categorical columns are excluded in the current implementation. The preprocessing workflow does not include categorical encoding.

## Model Development

**Algorithm:** Linear Regression

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values by learning the relationship between input features and a target variable.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Linear Regression |
| Training Data | 80% |
| Testing Data | 20% |
| Random State | 42 |
| Target Variable | SalePrice |
| Evaluation Metric | Mean Squared Error (MSE) |

The model is trained using the training dataset and generates predictions for the test dataset.

## Model Evaluation

The model performance is evaluated using Mean Squared Error (MSE).

**Recorded Result:**

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error | 1,359,611,455.66 |

Mean Squared Error measures the average squared difference between actual and predicted house prices. A lower MSE indicates smaller prediction errors.

### Actual vs Predicted Prices

The notebook also generates a scatter plot to compare actual house sale prices against the model's predicted values.

This visualization helps understand how closely the predictions align with the actual prices.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Algorithm | Linear Regression |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Google Colab / Jupyter Notebook |

## Project Structure

```text
house-price-prediction/
│
├── House_Price_Prediction.ipynb
├── train.csv
├── test.csv
├── house_price_model.pkl
└── README.md
```

The structure above represents the expected project files. Update the filenames according to the files available in your repository.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/saqlinn/house-price-prediction.git
```

### 2. Navigate to the project directory

```bash
cd house-price-prediction
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open the House Price Prediction notebook and execute the cells to reproduce the data preprocessing, model training, predictions, and evaluation workflow.

## Future Enhancements

- Include categorical feature encoding.
- Apply advanced data preprocessing techniques.
- Compare Linear Regression with Random Forest, Decision Tree, and Gradient Boosting models.
- Evaluate performance using MAE, RMSE, and R² score.
- Perform feature engineering and feature importance analysis.
- Improve prediction accuracy through hyperparameter tuning.
- Develop an interactive house price prediction web application.

## Author

**Saqlin Mustaq M**

B.Tech – Artificial Intelligence & Data Science

- GitHub: [@saqlinn](https://github.com/saqlinn)
- LinkedIn: [Saqlin Mustaq](https://www.linkedin.com/in/saqlin-mustaq-94021129a/)

---
