# AI-Powered Movie Review Sentiment Analysis

## Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning to analyze movie reviews and classify them into Positive, Neutral, or Negative sentiments. The dataset contains 5000 reviews of the movie Kalki along with user ratings.

The project demonstrates text preprocessing, sentiment labeling, feature extraction using TF-IDF, machine learning model training, and sentiment prediction.

---

## Objectives

* Analyze movie review text data.
* Generate sentiment labels from ratings.
* Clean and preprocess textual data.
* Convert text into numerical features using TF-IDF.
* Train a Machine Learning model for sentiment classification.
* Evaluate model performance.
* Predict sentiment for new reviews.

---

## Dataset

**Dataset:** Kalki Movie Reviews Dataset

### Columns

* **Comments** – User review text
* **Ratings** – Numeric rating provided by users

### Sentiment Mapping

| Rating | Sentiment |
| ------ | --------- |
| 7 - 10 | Positive  |
| 5 - 6  | Neutral   |
| 1 - 4  | Negative  |

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Regular Expressions (re)
* Jupyter Notebook
* Pickle

---

## Project Workflow

1. Load Dataset
2. Data Exploration
3. Sentiment Label Creation
4. Text Cleaning
5. TF-IDF Vectorization
6. Train-Test Split
7. Model Training using Multinomial Naive Bayes
8. Model Evaluation
9. Sentiment Prediction
10. Save Trained Model

---

## Project Structure

Sentiment_Analysis_Project/

├── dataset/

│   └── kalki_movie_reviews.csv

├── notebooks/

│   └── sentiment_analysis.ipynb

├── models/

│   ├── sentiment_model.pkl

│   └── tfidf_vectorizer.pkl

├── outputs/

│   ├── sentiment_pie_chart.png

│   └── final_sentiment_dataset.csv

├── requirements.txt

└── README.md

---

## Machine Learning Model

Algorithm Used:

* Multinomial Naive Bayes

Feature Extraction:

* TF-IDF Vectorizer

---

## Evaluation Metrics

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Sample Prediction

Input Review:

"The movie was fantastic and visually stunning."

Output:

Positive

---

## Future Enhancements

* Streamlit Web Application
* Real-Time Social Media Sentiment Analysis
* Deep Learning Models (LSTM, BERT)
* Power BI Dashboard
* Multi-language Sentiment Analysis

---

## Author

Pratyush Dash

Master of Computer Applications (MCA)

AI & Data Science Project
