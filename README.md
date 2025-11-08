# 🎵 Spotify Song Popularity Prediction & Concept Drift Analysis

Machine learning project that predicts the **popularity of songs** on Spotify and analyzes **concept drift** and **data drift** in musical data streams.  
Developed using the [**River**](https://riverml.xyz/) library for incremental learning.

---

## 🎯 Objective

To design a streaming data solution that:
- Predicts song popularity (“hit” vs “no hit”) using audio and metadata features.  
- Detects and analyzes **concept drift** and **data drift** in streaming data.  
- Performs regression to estimate continuous popularity scores.  
- Applies **clustering** and **text mining** for genre and lyric-based grouping.  

---

## 📊 Datasets

1. **Spotify Tracks Dataset** — [Kaggle link](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)  
   Used for classification, regression, and drift detection tasks.  

2. **English Songs Lyrics Dataset** — [Kaggle link](https://www.kaggle.com/datasets/razauhaq/english-songs-lyrics/data)  
   Used for text mining and genre classification.  

---

## ⚙️ Methodology

- **Classification Models:**  
  Hoeffding Adaptive Tree (HAT), Perceptron, Logistic Regression, Adaptive Random Forest (ARF), Boosting and Bagging with ADWIN.

- **Regression Models:**  
  Passive Aggressive Regressor, Hoeffding Adaptive Tree Regressor, ADWIN and Page-Hinkley for drift detection.

- **Clustering:**  
  DBStream to group songs by technical audio features.

- **Text Mining:**  
  Multinomial Naive Bayes for genre prediction based on lyrics.

---

## 📈 Results & Insights

- **Classification:**  
  Perceptron and ensemble models (ADWIN Boosting/Bagging) maintained high precision and adaptability to drift.

- **Regression:**  
  Passive Aggressive Regressor achieved stable performance, while HAT captured nonlinear relationships.

- **Clustering:**  
  DBStream formed coherent clusters aligned with musical styles and attributes.

- **Text Mining:**  
  Detected consistent patterns in song lyrics, identifying dominant emotions and genre features.

Overall, incremental models demonstrated strong adaptability and resilience under streaming conditions, outperforming traditional batch methods.

---

## 🧰 Tech Stack

- **Python 3**  
- **River**, **Scikit-learn**, **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, **NLTK**
