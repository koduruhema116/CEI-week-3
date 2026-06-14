# Customer Intelligence System using Classification, Ensemble Learning and Clustering

## Project Overview

This project develops an end-to-end Customer Intelligence System using machine learning techniques such as Clustering, Classification, and Ensemble Learning.

The objective is to identify countries that require the highest NGO intervention based on socio-economic and health indicators.

The project uses the "Unsupervised Learning on Country Data" dataset and transforms clustering results into risk categories for predictive modeling.

## Problem Statement

HELP International, an international humanitarian NGO, has raised approximately $10 million and wants to strategically allocate funds to countries that need aid the most.

The objective is to categorize countries based on development indicators and recommend countries that should be prioritized for financial assistance.

## Dataset Information

Dataset Size:

* Rows: 167 Countries
* Columns: 10 Features

Features:

* country
* child_mort
* exports
* health
* imports
* income
* inflation
* life_expec
* total_fer
* gdpp

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Validation
3. Feature Engineering
4. Feature Scaling
5. K-Means Clustering
6. DBSCAN Clustering
7. PCA Visualization
8. Risk Label Generation
9. Decision Tree Classification
10. Random Forest Classification
11. XGBoost Classification
12. Voting Ensemble Learning
13. Feature Importance Analysis
14. NGO Recommendation Engine


## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost


## Results

* Successfully segmented countries into development-based clusters.
* Generated High, Medium, and Low Risk categories.
* Built classification models to predict country risk.
* Applied ensemble learning for robust predictions.
* Identified countries requiring immediate NGO intervention.


## Business Insights

* GDP and Income strongly influence country development.
* Countries with high child mortality generally have lower development scores.
* Life expectancy is positively associated with GDP and income.
* Ensemble models improve prediction reliability.


## Repository Structure

Country-Intelligence-System/

├── Country-data.csv

├── Customer_Intelligence.ipynb

├── README.md

├── requirements.txt

├── outputs/

│ ├── cluster_plot.png

│ ├── pca_plot.png

│ ├── feature_importance.png

│ └── confusion_matrix.png

└── report.pdf


## Author

Celebal Excellence Internship – Week 3 Assignment
