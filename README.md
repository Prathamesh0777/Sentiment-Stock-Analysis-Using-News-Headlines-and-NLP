# Sentiment-Stock-Analysis-Using-News-Headlines-and-NLP
This project predicts stock market movement using news headlines and NLP. Text is cleaned, stemmed, and converted into features using a Bigram Bag-of-Words model. Logistic Regression, Random Forest, and Naive Bayes are trained, with Logistic Regression achieving the best accuracy (~86%).

# Stock Market Prediction Using News Headlines and NLP

## 📌 Project Overview

This project aims to predict stock market movement (Up or Down) using daily news headlines and Natural Language Processing (NLP). By analyzing the sentiment and patterns in news data, machine learning models are trained to forecast the direction of the Dow Jones Industrial Average (DJIA).

## 📊 Dataset

* **File Format:** CSV (`Stock Headlines.csv`)
* **Records:** ~4,100 rows (trading days)
* **Columns:** `Date`, `Label`, `Top1` to `Top25`
* **Description:** Each row contains the top 25 news headlines for a given day.
* **Target Label:**

  * `0` → Stock price goes down or remains the same
  * `1` → Stock price goes up

## ⚙️ Technologies Used

* Python
* Google Colab
* NumPy, Pandas
* NLTK (Text Preprocessing)
* Scikit-learn
* Matplotlib, Seaborn

## 🧹 Data Preprocessing

* Removed missing values
* Text cleaning (lowercasing, punctuation removal)
* Stopword removal
* Word stemming using Porter Stemmer
* Combined 25 headlines per day into a single text

## 🧠 Feature Engineering

* Bag of Words (Bigram model)
* Maximum features: 10,000

## 🤖 Machine Learning Models

* Logistic Regression
* Random Forest Classifier
* Multinomial Naive Bayes

## 📈 Model Performance

| Model               | Accuracy | Precision | Recall |
| ------------------- | -------- | --------- | ------ |
| Logistic Regression | ~86%     | 0.87      | 0.85   |
| Random Forest       | ~84%     | 0.81      | 0.89   |
| Naive Bayes         | ~84%     | 0.85      | 0.83   |

✅ **Logistic Regression performed best overall.**

## 🔮 Prediction Feature

The project includes a function that takes a new news headline as input and predicts whether the stock market will go **Up** or **Down/Same**.

## 📌 Conclusion

This project demonstrates how NLP combined with machine learning can be effectively used to analyze news sentiment and predict stock market trends.

## 🚀 Future Enhancements

* Use advanced NLP models like TF-IDF, Word2Vec, or BERT
* Add sentiment scores
* Include real-time news data
* Experiment with deep learning models

## 👤 Author

**Prathamesh Wavikar**

---

⭐ If you like this project, feel free to star the repository!
