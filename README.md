# Lung Cancer Prediction Using Deep Learning

## Overview

This project predicts the likelihood of lung cancer using patient health and lifestyle data. A deep learning model was developed using PyTorch and optimized using Optuna for hyperparameter tuning. The project aims to assist in early risk assessment through data-driven predictions.

## Features

* Data preprocessing and normalization
* Deep learning model built with PyTorch
* Hyperparameter optimization using Optuna
* Model evaluation using accuracy metrics
* Data visualization and analysis
* Interactive deployment support using Gradio

## Technologies Used

* Python
* Pandas
* NumPy
* PyTorch
* Scikit-learn
* Optuna
* Gradio
* Matplotlib
* Seaborn

## Dataset

The model is trained on a lung cancer dataset containing patient health indicators and lifestyle-related attributes. Data preprocessing techniques were applied to prepare the dataset for model training.

## Project Workflow

1. Data Collection and Loading
2. Data Preprocessing
3. Feature Scaling and Normalization
4. Train-Test Split
5. Deep Learning Model Development
6. Hyperparameter Optimization using Optuna
7. Model Training and Evaluation
8. Prediction Generation

## Model Architecture

The neural network consists of:

* Input Layer
* Two Hidden Layers with ReLU Activation
* Dropout Layers for Regularization
* Output Layer for Binary Classification

## Hyperparameter Optimization

Optuna was used to optimize:

* Hidden layer sizes
* Learning rate
* Dropout rate
* Batch size

This improved model performance by automatically searching for the best parameter combinations.

## Results

The trained model predicts whether a patient is at risk of lung cancer based on the provided health-related features. Model performance was evaluated using classification accuracy.

## Future Improvements

* Deploy as a web application
* Improve model performance using larger datasets
* Add Explainable AI (XAI) features
* Integrate real-world medical datasets
* Enhance user interface with Gradio

## Author

Keerthana P
