
# IMDb Movie Review Sentiment Analysis 🎬

A beginner-level Machine Learning project that classifies IMDb movie reviews as **Positive** or **Negative** using Natural Language Processing (NLP) and Naive Bayes algorithms.

## 📌 Project Overview

This project uses the IMDb Movie Review Dataset containing **50,000 movie reviews** to perform sentiment classification.

The objective is to preprocess textual data, convert reviews into numerical features using the **Bag of Words (BoW)** technique, and train different Naive Bayes models to predict the sentiment of movie reviews.

## 📂 Dataset

- **Dataset:** IMDb Movie Reviews
- **Total Records:** 50,000
- **Total Features:** 2

### Dataset Columns

| Column | Description |
|---|---|
| `review` | Movie review text |
| `sentiment` | Positive or Negative sentiment |

### Dataset Upload Note

I have the complete original IMDb dataset containing **50,000 rows**.

However, due to GitHub's file upload size restrictions (25 MiB per file through the web interface), I divided the dataset into two separate ZIP files so that both could be uploaded to the repository.

- `IMDB_Dataset_part1.zip` – First 25,000 reviews
- `IMDB_Dataset_part2.zip` – Remaining 25,000 reviews

**Important:** These are two parts of the same original dataset, not two different datasets. Together, they contain all 50,000 records.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn

## ⚙️ Project Workflow

1. Load and explore the dataset.
2. Remove HTML tags from reviews.
3. Convert text into lowercase.
4. Remove special characters.
5. Remove stopwords.
6. Apply stemming using Porter Stemmer.
7. Convert text into numerical features using Bag of Words.
8. Encode sentiment labels:
   - Positive = 1
   - Negative = 0
9. Split the dataset into training and testing sets.
10. Train and evaluate Naive Bayes classifiers.

## 🤖 Machine Learning Models

I implemented three Naive Bayes algorithms:

| Model | Description |
|---|---|
| Gaussian Naive Bayes | Uses Gaussian distribution for classification |
| Multinomial Naive Bayes | Commonly used for frequency-based text features |
| Bernoulli Naive Bayes | Designed for binary-valued features |

## 📊 Model Evaluation

The models are evaluated using **Accuracy Score** to compare their classification performance on the test dataset.

## 📁 Project Structure

```text
imdb-sentiment-analysis/
│
├── IMDb_Sentiment_Analysis.ipynb
├── IMDB_Dataset_part1.zip
├── IMDB_Dataset_part2.zip
└── README.md
```

## 📚 Key Learning Outcomes

Through this project, I practised:

- Text preprocessing using NLP techniques.
- Working with NLTK and Porter Stemmer.
- Converting text into numerical features using Bag of Words.
- Implementing different Naive Bayes classifiers.
- Training and testing machine learning models.
- Comparing model performance using accuracy.

## 📝 A Note About This Project

This is not an advanced Machine Learning project, and I do not claim it to be one.

I started learning Machine Learning around two months ago, and this was one of my basic **Sunday projects**. I built it in approximately **2–3 hours**, using the knowledge I had gained up to that point.

My intention was simple: take the concepts I had learned and apply them to a practical problem instead of just studying theory.

I also want to be transparent about the development process. I used **Artificial Intelligence (AI) as a learning and assistance tool** during this project. Whenever I got stuck or needed clarification, I asked for help, understood the suggestions, and used that assistance to move forward.

I am not claiming that every part of this project was completed independently without any help.

This implementation reflects my current understanding of NLP and basic Machine Learning. There are definitely areas where I can improve, experiment further, and write more optimized solutions as I continue learning.

**This project is a snapshot of my learning journey, not a claim of expertise.**

I am sharing it to document my progress, learn from feedback, and look back at how much I improve over time.

## 👨‍💻 Author

**Hozefa Saify**

BSc Data Science Student

Interested in Data Science, Machine Learning, Deep Learning, and NLP.
