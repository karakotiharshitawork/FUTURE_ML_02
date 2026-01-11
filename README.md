# FUTURE_ML_02
Machine Learning Internship Tasks at FUTURE INTERNS 
# Churn Prediction System – Task 2 (Machine Learning Internship)

## Overview
This project predicts which Spotify users are likely to churn (stop using premium subscription) using Machine Learning.  
It identifies key factors influencing churn and provides insights for business decisions.

## Dataset
- Source: Spotify User Behavior Dataset (Excel)  
- Columns include user age, gender, listening habits, subscription plan, and more.  
- Churn was derived from the column `premium_sub_willingness`.

## Tools & Libraries
- Python 3  
- Pandas (data handling)  
- Scikit-learn (Logistic Regression, Train-Test Split, Metrics)  
- Matplotlib (visualizations)

## Steps
1. Data loading and exploration  
2. Data cleaning and encoding categorical variables  
3. Feature selection and creation of `churn` target  
4. Train-Test split (80% train, 20% test)  
5. Train Logistic Regression model  
6. Evaluate using accuracy, confusion matrix, classification report  
7. Feature importance analysis  
8. Visualizations of top churn drivers

## Results
- Logistic Regression achieved **100% accuracy** on test set (simulated dataset).  
- Top features affecting churn identified with bar chart visualization.

## Files in Repository
- `FUTURE_ML_02.ipynb` – Jupyter Notebook with all code and outputs  
- `images/` – Screenshots of charts and analysis  
- `README.md` – Project description

## Insights
- Users not willing to take premium or low listening frequency are more likely to churn.  
- Subscription plan and listening habits are major factors influencing churn.

## How to Run
1. Open `FUTURE_ML_02.ipynb` in Jupyter Notebook or Google Colab  
2. Run all cells sequentially  
3. Ensure `Spotify_data.xlsx` is in the same folder or uploaded to Colab

