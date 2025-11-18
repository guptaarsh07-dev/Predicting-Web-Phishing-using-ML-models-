# Predicting-Web-Phishing-using-ML-models-
A machine learning–based phishing URL detector using lexical and structural features. Built an 88-feature dataset, reduced to 20 via feature selection, and trained 7 models including XGBoost and SVM, achieving 97.1% accuracy on public phishing URL datasets.
🔐 Phishing URL Detection System

A machine learning–based system for detecting phishing websites using lexical and structural URL features.

📌 Overview

This project builds an efficient phishing URL classifier by analyzing patterns within URLs—without requiring webpage content or network-level data. It extracts lexical and structural features, applies feature selection, and evaluates multiple machine learning models to identify malicious links with high accuracy.

✨ Features

✔ 88 engineered URL features including length, entropy, subdomain depth, character frequencies, and suspicious tokens

✔ Feature selection pipeline that reduces the dataset to 20 optimal features

✔ 7 ML models trained & tested, including:

XGBoost

Random Forest

Decision Tree

Logistic Regression

Support Vector Machine

K-Nearest Neighbors

Voting Classifier (Ensemble)

✔ Achieved 97.1% accuracy on public phishing URL datasets

✔ Lightweight and suitable for real-time phishing detection

🧠 Tech Stack

Python

Scikit-learn

XGBoost

NumPy, Pandas

Matplotlib/Seaborn (for visualization)


🚀 How It Works

Extract features from URLs (lexical + structural)

Apply feature selection to retain the most impactful attributes

Train ML models and compare performance

Evaluate final model using accuracy, precision, recall, F1-score

Export trained classifier for deployment

📊 Results

Best Model: XGBoost / Voting Classifier

Accuracy: 97.1%

Conclusion: URL-based classification alone can effectively identify phishing URLs.



📘 Future Enhancements

Integration into a browser extension

Real-time URL scanning API

Deep learning–based feature extraction

Hybrid URL + HTML content model

