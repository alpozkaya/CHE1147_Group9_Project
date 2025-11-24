# Predicting Polymer Properties with 2D RDKit Descriptors: A Multi-Model ML Approach

This repository contains the final submission for CHE1147 – Group 9, where we develop machine learning models to predict polymer properties (Tg, FFV, Density, Rg, Tc) using RDKit molecular descriptors and multiple ML algorithms.

## The project demonstrates:
- Data preprocessing
- RDKit descriptor generation
- Automated feature selection
- Model training & hyperparameter tuning
- Evaluation metrics & visualization

## Project Structure
```
CHE1147_Project/
│
├── data/
│   ├── train.csv
│   ├── Tc.csv
│   ├── FFV.csv
│   └── Tg.csv
│
├── eda_reports/
│   └── EDA_Report.html
│
├── saved_models/
│   └── ... (all trained models except for FFV Randomforest model too large for git)
│
├── src/
│   └── CHE1147_Project_Final.ipynb
│
├── environment.yml
└── README.md
└── .gitignore
```
## Environment Setup
1. Create the environment
```
conda env create -f environment.yml
```
2. Activate the environment
```
conda activate che1147_group9
```
3. Launch Jupyter
```
jupyter notebook
```
4. Then open:
src/CHE1147_Project_Final.ipynb

## How to Run the Project
1. Create the Conda environment
2. Activate it
3. Open the notebook
4. Run cells from top to bottom
All plots, model evaluations, and saved model files will be generated automatically.

## Project Features
Feature Selection Pipeline:
- Variance threshold filtering
- Correlation filtering
- Random Forest importance
- Cumulative importance thresholding

Machine Learning Models
- Linear Regression (baseline)
- SGDRegressor (with standardization)
- Random Forest Regressor
- XGBoost Regressor

Evaluation Metrics:
- R²
- RMSE
- MAE

Model Saving:
- All tuned models are stored in: saved_models/

## Authors
- Papina Gnaneswaran
- Cynthia He
- Onur Ozkaya