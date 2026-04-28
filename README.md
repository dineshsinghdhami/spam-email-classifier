# 📧 Spam Email Classifier

The **Spam Email Classifier** is a machine learning project that detects whether a message is **Spam or Not Spam (Ham)**.

It uses Natural Language Processing (NLP) techniques and a Naive Bayes algorithm to classify text messages with high accuracy.

---

## 🎯 Project Background

This project was developed by **Dinesh Singh Dhami** as a beginner-friendly machine learning application to understand:

* Text preprocessing
* Feature extraction (TF-IDF)
* Model training & evaluation
* Real-world NLP applications

It serves as a foundational project for learning machine learning concepts and building intelligent text-based systems.

---

## 🚀 Key Features

* 📩 Classifies messages as Spam or Not Spam
* 🧹 Text preprocessing (lowercasing, symbol removal)
* 🔢 Feature extraction using TF-IDF
* 🤖 Machine learning model (Naive Bayes)
* 📊 High accuracy (~95%+)
* 🧪 Custom message testing

---

## 🧪 Tech Stack

**Backend / ML:**

* Python
* Scikit-learn

**Development Environment:**

* Jupyter Notebook

**Libraries Used:**

* Pandas
* NumPy

---

## 📁 Project Structure

```id="4b9p3y"
spam-email-classifier/
├── spam_classifier.ipynb
├── spam.csv
├── requirements.txt
└── README.md
```

---

## 🔄 Project Workflow

1. Load dataset
2. Clean text data
3. Convert labels (Spam / Ham → 1 / 0)
4. Apply TF-IDF vectorization
5. Split dataset (train/test)
6. Train Naive Bayes model
7. Evaluate accuracy
8. Test custom inputs

---

## 🤖 Model Used

**Multinomial Naive Bayes**

Why this model?

* Fast and efficient
* Performs well on text classification
* Suitable for beginner-level projects

---

## 📊 Results

* Achieved accuracy: **~95%+**
* Successfully classifies spam and non-spam messages

---

## 🧪 Example

**Input:**

```id="k6n3p8"
"Congratulations! You won a free prize"
```

**Output:**

```id="n8v1s2"
Spam
```

---

## ▶️ How to Run the Project

1. Clone the repository

```id="w4z9k1"
git clone <your-repo-link>
```

2. Install dependencies

```id="x2o8l6"
pip install pandas scikit-learn
```

3. Run Jupyter Notebook

```id="r7m1q3"
jupyter notebook
```

4. Open the notebook and run all cells

---

## ⚠️ Common Issues

* File not found → Ensure dataset is in correct location
* Encoding error → Use `encoding='latin-1'`
* Module not found → Install required libraries

---

## 🚀 Future Improvements

* Use Logistic Regression / Deep Learning
* Add stopword removal
* Deploy using Flask
* Build a web interface

---

## 🤝 Contributions

Contributions are welcome for learning purposes.

---

## 👨‍💻 Author Information

**Name:** Dinesh Singh Dhami

**GitHub:** https://github.com/dineshsinghdhami

**Email:** [dineshdhamidn@gmail.com](mailto:dineshdhamidn@gmail.com)

---

## ⭐ Support

If you like this project, give it a star and share!
