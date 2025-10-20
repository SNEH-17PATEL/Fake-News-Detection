# 📰 Fake News Detection System

This project detects whether a news article is **fake or real** using **Natural Language Processing (NLP)** and a **Logistic Regression** classifier in Python.  
It includes data preprocessing, feature extraction, model training, evaluation, and a predictive system for new news content.

---

## 📊 Project Overview

The dataset contains news articles with labels `FAKE` or `REAL`.  
This project performs:
- Data cleaning and preprocessing (removing stopwords, stemming)  
- Text vectorization using TF-IDF  
- Splitting data into training and testing sets  
- Training a Logistic Regression classifier  
- Evaluating model performance using accuracy score  
- Predicting new news articles as fake or real  

---

## 🧰 Tech Stack

- **Python 3**  
- **NumPy** — for numerical computations  
- **Pandas** — for data manipulation  
- **NLTK** — for text preprocessing  
- **Scikit-learn** — for machine learning  
- **Matplotlib** — for optional visualization  

---

## 📂 Dataset

- **File used:** `fake_or_real_news.csv`  
- Columns include:
  - `title`: Title of the news article  
  - `text`/`content`: Full news content  
  - `label`: 0 = FAKE, 1 = REAL  

You can download it from [Fake or Real News Dataset on Kaggle](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)

---

## 🚀 Features & Workflow

1. **Data Preprocessing**  
   - Remove unwanted characters and punctuation  
   - Convert text to lowercase  
   - Remove stopwords (e.g., "the", "a")  
   - Apply stemming to reduce words to root form  

2. **Text Vectorization**  
   - Convert text to numerical data using **TF-IDF**  

3. **Model Training & Evaluation**  
   - Logistic Regression classifier trained on preprocessed text  
   - Accuracy measured on training and testing datasets  

4. **Predictive System**  
   - Input a news article to classify it as fake or real  

---

## ⚙️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/SNEH-17PATEL/Fake-News-Detection.git
cd Fake-News-Detection
```

### 2. Install Dependencies
```bash
pip install numpy pandas scikit-learn nltk matplotlib
```

### 3. Download NLTK Stopwords
```bash
import nltk
nltk.download('stopwords')
```

### 4. Add Dataset
Place the `fake_or_real_news.csv` file in the project directory.
else:
    print("News is Real")
