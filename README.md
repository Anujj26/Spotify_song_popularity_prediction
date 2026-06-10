# 🎵 Spotify Song Popularity Prediction

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/jupyter-notebook-orange.svg)](https://jupyter.org/)
[![ML Framework](https://img.shields.io/badge/scikit--learn-latest-green.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/xgboost-latest-red.svg)](https://xgboost.readthedocs.io/)
[![Dataset](https://img.shields.io/badge/Kaggle-Spotify%20Tracks%20DB-cyan.svg)](https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db)

This repository contains a comprehensive Machine Learning project to analyze and predict the popularity of songs on Spotify based on their audio features. This project was developed as part of the **Data Mining and Warehousing (DMW)** subject curriculum.

---

## 📌 Project Overview
With millions of tracks on music platforms, understanding what makes a song "popular" is a high-value question for artists, record labels, and recommendation systems. This project utilizes data mining algorithms, exploratory data analysis (EDA), and machine learning (both **Classification** and **Regression**) to identify the key audio attributes that drive song popularity and build models to predict them.

---

## 📊 Dataset & Audio Features
The dataset used in this project is the **Spotify Tracks DB** from Kaggle, containing approximately **232,000 tracks** across **26 genres**. The analysis uses the following audio features extracted from the Spotify Web API:

*   **Acousticness**: A confidence measure from 0.0 to 1.0 of whether the track is acoustic.
*   **Danceability**: How suitable a track is for dancing (0.0 to 1.0).
*   **Energy**: A measure of intensity and activity (0.0 to 1.0).
*   **Instrumentalness**: Predicts whether a track contains no vocals (0.0 to 1.0).
*   **Liveness**: Detects the presence of an audience in the recording.
*   **Loudness**: The overall loudness of a track in decibels (dB).
*   **Speechiness**: Detects the presence of spoken words in a track.
*   **Tempo**: The overall estimated tempo of a track in beats per minute (BPM).
*   **Valence**: A measure from 0.0 to 1.0 describing the musical positiveness conveyed by a track.
*   **Key, Mode, and Time Signature**: Musical notations of the track.
*   **Popularity (Target)**: The popularity of the track (0 to 100), calculated by Spotify's algorithm based on stream counts.

---

## ⚙️ System Workflow
The pipeline runs through data loading, EDA, feature processing, modeling, and evaluation.

```mermaid
graph TD
    A[SpotifyFeatures.csv] --> B[Data Cleaning & Missing Value Check]
    B --> C[Exploratory Data Analysis - EDA]
    C --> D[Feature Encoding - Key, Mode, Time Signature]
    D --> E[Data Splitting - 80% Train, 20% Validation]
    E --> F[Classification Task <br> Threshold >= 57]
    E --> G[Regression Task <br> Continuous Target 0-100]
    
    F --> F1[Logistic Regression]
    F --> F2[Decision Tree]
    F --> F3[Random Forest Classifier]
    F --> F4[K-Nearest Neighbors]
    F --> F5[XGBoost Classifier]
    
    G --> G1[Random Forest Regressor]
    G --> G2[XGBoost Regressor]
    
    F1 & F2 & F3 & F4 & F5 --> H[Classification Evaluation <br> Accuracy & AUC]
    G1 & G2 --> I[Regression Evaluation <br> R² Score & RMSE]
```

---

## 🏆 Model Performance & Comparison

### 1. Classification (Binary Target: Popular vs. Not Popular)
For the classification task, song popularity was binarized (Popular if $\ge 57$, otherwise Not Popular). The models yielded the following results on the validation set:

| Model | Accuracy (%) | AUC Score |
| :--- | :---: | :---: |
| **🏆 Random Forest Classifier** | **92.14%** | **0.8331** |
| 🥈 Decision Tree Classifier | 85.12% | 0.8117 |
| 🥉 XGBoost Classifier | 79.32% | 0.5263 |
| Logistic Regression | 78.95% | 0.5000 |
| K-Nearest Neighbors (KNN) | 77.34% | 0.6152 |
| Linear SVC (subset) | 72.20% | 0.5902 |

### 2. Regression (Continuous Target: Popularity Score 0 - 100)
For predicting the exact popularity score of a song, regression models were trained:

| Model | $R^2$ Score | RMSE |
| :--- | :---: | :---: |
| **🏆 Random Forest Regressor** | **0.5724** | **11.93** |
| XGBoost Regressor | 0.3755 | 14.42 |

### 🔍 Key Insights
1. **Ensemble Methods Dominate**: Random Forest models out-performed all other classifiers and regressors, showing that tree-based bagging methods effectively capture non-linear relationships in musical characteristics without overfitting.
2. **Feature Importance**: Features like **loudness**, **energy**, **acousticness**, and **danceability** were found to have the highest influence on song popularity.
3. **Sample Prediction**: Using the trained Random Forest Regressor, a sample song with standard pop attributes (danceability = 0.75, energy = 0.80, acousticness = 0.45, valence = 0.65) predicted a popularity score of **~50.55**.

---

## 📂 Project Structure
```text
Spotify_song_popularity_prediction/
├── .gitignore
├── requirements.txt
├── README.md
└── Spotify_Song_Popularity_Prediction.ipynb
```

---

## 🚀 How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/Anujj26/Spotify_song_popularity_prediction.git
cd Spotify_song_popularity_prediction
```

### 2. Install Dependencies
Ensure you have Python installed, then install the required libraries:
```bash
pip install -r requirements.txt
```

### 3. Download the Dataset
1. Visit the Kaggle page: [Spotify Tracks DB](https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db).
2. Download `SpotifyFeatures.csv`.
3. Place `SpotifyFeatures.csv` directly into the root folder of this project.

### 4. Run the Jupyter Notebook
Start the Jupyter Notebook interface and open the prediction file:
```bash
jupyter notebook
```
Open **`Spotify_Song_Popularity_Prediction.ipynb`** and run the cells sequentially to reproduce the results and graphs.

---

## 👥 Contributors
*   **Anuj** - Project Lead & Developer
