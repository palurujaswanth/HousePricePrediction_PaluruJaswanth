# House Price Prediction Using Machine Learning

## Project Overview

This project aims to predict house prices using Machine Learning techniques based on various property characteristics such as area, number of bedrooms, bathrooms, parking availability, furnishing status, and location-related features. The objective is to build and evaluate regression models that can accurately estimate property prices and identify the factors that most strongly influence housing values.

## Dataset

**Dataset Name:** Housing Prices Dataset

**Source:** Kaggle

The dataset contains residential property information along with their corresponding selling prices. It includes both numerical and categorical features that describe different aspects of a house.

### Features

* Area
* Bedrooms
* Bathrooms
* Stories
* Main Road Access
* Guest Room
* Basement
* Hot Water Heating
* Air Conditioning
* Parking
* Preferred Area
* Furnishing Status

### Target Variable

* Price

## Project Objectives

* Load and explore the housing dataset.
* Clean and preprocess the data.
* Convert categorical variables into numerical format.
* Train regression models for house price prediction.
* Compare model performance using evaluation metrics.
* Visualize important patterns and relationships in the data.
* Identify the features that have the greatest impact on house prices.

## Technologies Used

* Python 3.x
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

## Project Structure

```text
HousePricePrediction_Jaswanth/

│
├── analysis.ipynb
├── Housing.csv
├── README.md
├── summary.pdf
│
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    └── actual_vs_predicted.png
```

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Checked for missing values.
3. Removed duplicate records.
4. Converted categorical features using One-Hot Encoding.
5. Prepared feature and target variables.
6. Split the dataset into training and testing sets (80:20 ratio).

## Machine Learning Models

### 1. Linear Regression

A baseline regression model used to establish a relationship between house features and price.

### 2. Random Forest Regressor

An ensemble learning method that uses multiple decision trees to improve prediction accuracy and capture complex relationships within the data.

## Evaluation Metrics

The models were evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

These metrics help measure prediction accuracy and compare model performance.

## Data Visualization

The following visualizations were created:

1. House Price Distribution Histogram
2. Correlation Heatmap
3. Actual vs Predicted Price Scatter Plot

These charts provide insights into price distribution, feature relationships, and model performance.

## Key Findings

* Property area is one of the strongest predictors of house price.
* Number of bathrooms and parking spaces significantly affect property value.
* Houses located in preferred areas generally have higher prices.
* Air conditioning and other amenities contribute positively to house prices.
* Random Forest Regressor performs better than Linear Regression in predicting house prices.

## Challenges Faced

* Converting categorical variables into a machine-learning-friendly format.
* Selecting the most suitable regression model.
* Interpreting feature importance and model evaluation metrics effectively.

## Conclusion

This project demonstrates how machine learning can be applied to real estate price prediction. The Random Forest Regressor achieved better performance compared to Linear Regression, providing more accurate house price estimates. The findings highlight the importance of property size, amenities, and location in determining housing values.

## Future Improvements

* Include additional location-based features.
* Use larger and more diverse housing datasets.
* Experiment with advanced models such as XGBoost and Gradient Boosting.
* Deploy the model as a web application for real-time price prediction.

## Author

**Paluru Jaswanth**

Computer Science Engineering
