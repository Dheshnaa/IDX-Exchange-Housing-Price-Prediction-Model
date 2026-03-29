# Real Estate Price Prediction Project

This project builds a machine learning workflow for predicting residential home sale prices using CRMLS sold-property data from California. The work focuses on preparing raw housing records, exploring the data, transforming features into a model-ready format, and comparing regression models to understand which approaches perform best.

## Project Overview

The goal of this project is to estimate **`ClosePrice`** from property characteristics in a structured and reproducible way. The pipeline covers the full machine learning process:

- accessing and organizing recent sold-property data
- cleaning and filtering the dataset
- performing exploratory data analysis
- preprocessing and encoding features
- normalizing numerical variables when appropriate
- training and evaluating multiple regression models

The analysis is restricted to:

- **PropertyType = Residential**
- **PropertySubType = SingleFamilyResidence**

This keeps the dataset focused on a consistent property segment and improves the quality of modeling comparisons.

## Dataset

The project uses recent **CRMLS sold-property files** downloaded from the California raw data directory. The data includes housing features such as:

- sale price
- living area
- bedroom count
- bathroom count
- lot size
- year built
- location-related variables
- property type information
- other structural and listing-related attributes

Feature definitions are informed by the **Trestle Property MetaData** documentation so each column can be interpreted correctly before analysis.

## Data Cleaning

A major part of the project is preparing raw real estate data for analysis. The cleaning process includes:

- confirming dataset access and file integrity
- selecting the relevant date range of records
- restricting the data to residential single-family homes
- removing duplicates when necessary
- inspecting data types and converting columns to usable formats
- handling invalid or unrealistic values
- managing missing values through:
  - dropping unusable records
  - imputing values where appropriate
  - flagging missingness when useful

Cleaning is important because housing data often contains inconsistent formatting, sparsity, and fields that are not directly usable by machine learning models.

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) is used to understand the distribution, scale, and quality of the main variables before modeling.

The EDA focuses on variables such as:

- `ClosePrice`
- `LivingArea`
- `Bedrooms`
- `Bathrooms`
- `LotSize`

Typical analysis includes:

- summary statistics
- histograms and distribution plots
- missing-value inspection
- outlier detection
- comparisons between important property features and sale price

This step helps identify skewed variables, unusual price ranges, and relationships that may influence model performance.

## Preprocessing

After cleaning and exploration, the data is prepared for machine learning.

### Categorical Encoding

Since many housing fields are categorical, they must be converted into numeric form before modeling. This is done using encoding techniques such as:

- **one-hot encoding** for nominal categorical variables
- grouping or simplifying rare categories when needed

### Train/Test Split

To better reflect real-world prediction, the project uses a time-based split:

- **training set:** earlier months of data
- **test set:** most recent month of data

This avoids leakage from future records into training and makes evaluation more realistic.

## Normalization and Scaling

Numerical features may have very different ranges. For example:

- living area may be in the thousands
- lot size may be much larger
- bedroom counts remain small integers

For models that are sensitive to feature scale, normalization or standardization is applied when needed. This helps keep model inputs consistent and can improve training stability and interpretability.

Scaling is especially relevant for linear models and some distance- or regularization-based methods. For tree-based models, scaling is often less critical, but it may still be included as part of a structured preprocessing pipeline.

## Modeling

The project compares several regression models to predict sale prices.

### Baseline Model

A **Linear Regression** model is used as the starting point. This provides a simple benchmark for understanding how much predictive signal exists in the cleaned features.

### Additional Models

To capture nonlinear relationships, the project also explores:

- **Decision Tree Regressor**
- **Random Forest Regressor**

These models help test whether more flexible structure improves predictive accuracy over the linear baseline.

### Advanced Models

More advanced boosting-based methods are also considered, such as:

- **XGBoost**
- **LightGBM** (if used)

These models are useful for structured tabular housing data because they can capture complex feature interactions and often outperform simpler methods.

Light hyperparameter tuning may be applied to settings such as:

- tree depth
- learning rate
- number of estimators

## Evaluation

Model performance is measured using multiple regression metrics.

### Main Metrics

- **R²** — measures how much variance in sale price is explained by the model
- **MAPE** — Mean Absolute Percentage Error
- **MdAPE** — Median Absolute Percentage Error

Using more than one metric provides a more complete view of performance, especially in housing data where price ranges can vary widely.

The project also examines model behavior across different price bands to understand whether predictions are stronger for lower-, mid-, or higher-priced homes.

## Key Workflow Summary

The full workflow of the project is:

1. collect and understand the raw housing data  
2. clean and filter the relevant records  
3. explore distributions and missingness through EDA  
4. preprocess features with encoding and scaling  
5. split the data into train and test sets by time  
6. train baseline, tree-based, and advanced models  
7. evaluate results using R², MAPE, and MdAPE  

## Deliverables

The project is organized through notebooks and outputs covering each stage of the workflow, such as:

- exploration notebook
- preprocessing notebook
- baseline model notebook
- model comparison notebook
- advanced modeling notebook
- evaluation notebook
- cleaned dataset exports
- metric summary tables

## Conclusion

This project demonstrates a full machine learning pipeline for real estate price prediction using residential single-family home sales data. The emphasis is not only on fitting models, but also on building a reliable process for cleaning messy raw data, understanding the structure of the housing market through EDA, preparing features appropriately, and comparing models in a meaningful way.

By combining careful preprocessing with multiple modeling approaches, the project creates a strong foundation for analyzing housing prices and improving predictive accuracy over time.
