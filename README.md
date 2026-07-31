# Amazon Product Reviews Sentiment Analysis

## Overview

This project applies **Natural Language Processing (NLP)** and **Machine Learning** techniques to analyze Amazon product reviews. The goal is to predict the sentiment or rating of a review based on its textual content and additional metadata.

The project includes data exploration, text preprocessing, feature engineering, visualization, traditional machine learning models, and an Artificial Neural Network (ANN) for multi-class classification.

---

## Project Objectives

* Analyze Amazon customer reviews.
* Perform exploratory data analysis (EDA).
* Clean and preprocess textual data.
* Convert text into numerical features using NLP techniques.
* Train and evaluate Machine Learning and Deep Learning models.
* Predict review ratings from user input.

---

## Dataset

The project uses an Amazon Reviews dataset containing information such as:

* Review text
* Review title
* Product rating (1–5)
* Product recommendation
* Product ID (ASIN)
* Reviewer information

The dataset is used for both binary sentiment analysis and multi-class rating prediction.

---

## Project Workflow

### 1. Data Loading

* Loaded the Amazon reviews dataset using **Pandas**
* Inspected dataset structure and data types
* Checked for missing values
* Generated descriptive statistics

---

### 2. Exploratory Data Analysis (EDA)

Performed several analyses to better understand the dataset, including:

* Rating distribution
* Positive vs. negative sentiment distribution
* Product popularity (ASIN frequency)
* Word frequency visualization
* Random review inspection

Visualizations were created using:

* Matplotlib
* Seaborn

---

### 3. Data Preprocessing

The text preprocessing pipeline includes:

* Lowercasing text
* Removing punctuation
* Tokenization
* Stop-word removal
* Porter stemming
* Combining review title and review text
* Handling missing values
* Creating sentiment labels from review ratings

Sentiment mapping:

| Rating | Sentiment |
| ------ | --------- |
| 1–3    | Negative  |
| 4–5    | Positive  |

---

### 4. Feature Engineering

The project converts textual data into machine-learning-ready features using:

* **TF-IDF Vectorization**
* **CountVectorizer**
* Additional recommendation feature (`reviews.doRecommend`)

To improve class balance, **SMOTE (Synthetic Minority Oversampling Technique)** was applied.

---

## Machine Learning Model

An **XGBoost Classifier** was trained to predict review ratings.

### Workflow

* Train/Test Split
* Feature Extraction
* Model Training
* Accuracy Evaluation
* Interactive prediction from user input

---

## Deep Learning Model

A fully connected **Artificial Neural Network (ANN)** was implemented using TensorFlow/Keras.

Architecture:

* Dense Layer (256 neurons, ReLU)
* Dropout (0.6)
* Dense Layer (128 neurons, ReLU)
* Dropout (0.4)
* Output Layer (Softmax)

Training configuration:

* Adam Optimizer
* Categorical Crossentropy Loss
* Validation Split
* Multi-class Classification (5 ratings)

The trained network predicts review ratings from new user-entered reviews.

---

## Technologies Used

### Programming Language

* Python

### Data Analysis

* Pandas
* NumPy

### Visualization

* Matplotlib
* Seaborn

### Natural Language Processing

* NLTK
* Porter Stemmer
* Stopword Removal
* Tokenization

### Feature Engineering

* TF-IDF Vectorizer
* CountVectorizer

### Machine Learning

* Scikit-learn
* XGBoost
* SMOTE (imbalanced-learn)

### Deep Learning

* TensorFlow
* Keras

---

## Project Structure

```text
├── Amazon_reviews_Sentiment_Analysis.ipynb
├── amazon_reviews.csv
├── README.md
```

---

## Future Improvements

Some possible enhancements include:

* Hyperparameter tuning
* Transformer-based models (BERT, RoBERTa)
* Model comparison using additional evaluation metrics
* Deployment as a web application using Streamlit or Flask
* Cross-validation and model optimization
* Interactive dashboard for review analytics

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Natural Language Processing
* Text preprocessing pipelines
* Exploratory Data Analysis
* Feature engineering
* Class imbalance handling using SMOTE
* Traditional Machine Learning
* Deep Learning with TensorFlow/Keras
* Model evaluation and prediction
* End-to-end NLP workflow development

---

## Author

**Ahmed Okasha**

Master's Student in Computational Modeling and Simulation
TU Dresden
