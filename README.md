# # Spam Email Classifier

A beginner-friendly machine learning project that detects whether a message is Spam or Not Spam (Ham) using Natural Language Processing (NLP) and the Multinomial Naive Bayes algorithm.

---

## # Project Background

This project was built as part of my machine learning learning journey to understand the fundamentals of Natural Language Processing (NLP), text preprocessing, feature extraction using TF-IDF, and spam classification with the Multinomial Naive Bayes algorithm.

The project covers:

* Text preprocessing
* Feature extraction using TF-IDF
* Model training and evaluation
* Real-world text classification

---

## # Project Features

* Classifies messages as Spam or Not Spam
* Text preprocessing with lowercasing and symbol removal
* TF-IDF feature extraction
* Multinomial Naive Bayes classifier
* High accuracy of approximately 95%+
* Supports custom message testing

---

## # Project Structure

```text
spam-email-classifier/
├── spam_classifier.ipynb
├── spam.csv
├── requirements.txt
└── README.md
```

---

## # Project Workflow

1. Load the dataset
2. Clean the text data
3. Convert labels (Spam/Ham → 1/0)
4. Apply TF-IDF vectorization
5. Split the dataset into training and testing sets
6. Train the Multinomial Naive Bayes model
7. Evaluate model accuracy
8. Test custom messages

---

## # Technologies Used

* Python
* Scikit-learn
* Pandas
* NumPy
* Jupyter Notebook

---

## # Example

Input

```text
Congratulations! You won a free prize
```

Output

```text
Spam
```

---

## # Results

Accuracy achieved: Approximately 95%+

Successfully classifies spam and non-spam messages.

---

##  License

- This projects is free to use for personal and educational purposes.  

---

## # Author

**Dinesh Singh Dhami**

- Website: https://dineshsinghdhami.com.np
- GitHub: https://github.com/dineshsinghdhami
- Email: dineshdhamidn@gmail.com

