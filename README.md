# Binary Classification with Neural Networks on the Census Income Dataset

## Income Prediction Workshop

This repository contains a Jupyter Notebook named `census_income_workshop.ipynb`, which implements a machine learning model to predict whether an individual's income exceeds **$50,000** based on the **Census Income / Adult Dataset**.

The project follows a structured machine learning workflow, starting from data preparation and preprocessing to model training, evaluation, and prediction.

---

## Project Overview

The main objective of this workshop is to build and train a **Neural Network using PyTorch** for a binary classification task on tabular data.

The model classifies whether a person's income is:

- `<=50K`
- `>50K`

---

## Key Features

- Data cleaning and preprocessing
- Handling missing values
- Encoding categorical features
- Standardizing continuous features
- Converting data into PyTorch tensors
- Building a custom neural network model
- Training the model using PyTorch
- Evaluating model performance
- Optional prediction function for new user inputs

---

## Dataset

The project uses the **Census Income Dataset**, also known as the **Adult Dataset**.

The dataset contains information such as:

- Age
- Workclass
- Education
- Marital status
- Occupation
- Relationship
- Race
- Gender
- Hours per week
- Native country
- Income category

The target variable is income, which indicates whether the income is above or below `$50K`.

---

## Project Workflow

### 1. Data Preparation

In this step, the raw dataset is cleaned and prepared for training.

Tasks performed:

- Loaded the dataset
- Handled missing values
- Separated categorical and continuous features
- Encoded categorical variables
- Standardized continuous variables
- Converted the processed data into PyTorch tensors
- Split the dataset into training and testing sets

---

### 2. Model Design

A custom neural network model is created using PyTorch.

The model includes:

- A custom `TabularModel` class using `nn.Module`
- Embedding layers for categorical features
- Batch normalization for continuous features
- Fully connected hidden layers
- Dropout for regularization
- Output layer for binary classification

---

### 3. Training and Evaluation

The model is trained for **300 epochs**.

Training components used:

- Loss Function: `CrossEntropyLoss`
- Optimizer: `Adam`

After training, the model is evaluated using the test dataset.

Evaluation metrics include:

- Final loss
- Accuracy

---

### 4. Prediction Function

The notebook also includes an optional prediction function.

This function allows users to enter new input data and get a real-time prediction from the trained model.

The prediction output shows whether the income is expected to be:

- `<=50K`
- `>50K`

---

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Project Files

```text
Binary-Classification-with-Neural-Networks-on-the-Census-Income-Dataset/
│
├── census_income_workshop.ipynb
├── income.csv
└── README.md
