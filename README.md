# 📰 News Category Classification Using Naive Bayes

## 📌 Project Overview

News Category Classification is a Machine Learning project that automatically classifies news articles into their appropriate categories using the **Multinomial Naive Bayes algorithm**.

The project aims to make news classification easier and faster by reducing the need for manual sorting of large volumes of news articles.

## 🎯 Problem Statement

With a large number of news articles published every day, manually organizing them into different categories can be difficult and time-consuming.

This project develops a Machine Learning model that learns from news article content and predicts the appropriate category automatically.

## 📂 Dataset Description

The dataset used in this project is `news_category_classification.csv`.

It contains the following columns:

- **Title:** Headline of the news article.
- **Content:** Information provided in the news article.
- **Category:** Category to which the news article belongs.

**Input (X):** News article information.

**Target (Y):** Category.

The model uses the `content` column for text feature extraction and classification.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- Machine Learning
- Natural Language Processing (NLP)

## ⚙️ Project Workflow

1. Import the required libraries.
2. Load the news dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Separate input features (X) and target (Y).
5. Split the dataset into training and testing sets.
6. Apply CountVectorizer for text feature extraction.
7. Build the Multinomial Naive Bayes model.
8. Train the Machine Learning model.
9. Evaluate the model.
10. Predict news categories using new text.

## 🤖 Machine Learning Algorithm

**Multinomial Naive Bayes**

Multinomial Naive Bayes is a classification algorithm commonly used for text classification tasks. It predicts categories based on the frequency of words in the given text.

## 🔍 Model Prediction

The trained model can predict categories for new news content.

Example input:

`Innovations in artificial intelligence continue`

The model processes the text and predicts its corresponding news category.

## 📊 Model Evaluation

The model is evaluated using the test dataset with the accuracy score provided by Scikit-learn's `score()` method.

## 💡 Project Objective

To develop a Machine Learning model that automatically classifies news articles, making news organization faster and easier.

## 🚀 Future Improvements

- Improve text preprocessing.
- Experiment with different classification algorithms.
- Improve model performance.
- Develop a simple web application for news category prediction.

## 👩‍💻 Project Type

Machine Learning – Supervised Learning – Classification

---

**Learning through practical implementation!** 🌱
