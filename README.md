# Spam Email Classifier

A beginner-friendly machine learning project that detects whether a message is Spam or Not Spam (Ham) using Natural Language Processing (NLP) and the Multinomial Naive Bayes algorithm.

# Project Background

This project was developed by Dinesh Singh Dhami to learn the fundamentals of machine learning and natural language processing.

The project covers:

- Text preprocessing
- Feature extraction using TF-IDF
- Model training and evaluation
- Real-world text classification

# Project Features

Classifies messages as Spam or Not Spam
Text preprocessing with lowercasing and symbol removal
TF-IDF feature extraction
Multinomial Naive Bayes classifier
High accuracy of approximately 95%+
Supports custom message testing

# Project Structure

```text
spam-email-classifier/
├── spam_classifier.ipynb
├── spam.csv
├── requirements.txt
└── README.md
```

# Project Workflow

1. Load the dataset
2. Clean the text data
3. Convert labels (Spam/Ham → 1/0)
4. Apply TF-IDF vectorization
5. Split the dataset into training and testing sets
6. Train the Multinomial Naive Bayes model
7. Evaluate model accuracy
8. Test custom messages

# Model Used

Multinomial Naive Bayes

Why this model?

- Fast and efficient
- Performs well for text classification
- Beginner-friendly machine learning algorithm

# Results

Accuracy achieved: Approximately 95%+

Successfully classifies spam and non-spam messages.

# Example

Input

```text
Congratulations! You won a free prize
```

Output

```text
Spam
```

# Technologies Used

Python
Scikit-learn
Pandas
NumPy
Jupyter Notebook

# Installation

1. Clone the repository

```bash
git clone <your-repository-link>
```

2. Open the project folder

```bash
cd spam-email-classifier
```

3. Install the required packages

```bash
pip install pandas scikit-learn numpy
```

4. Start Jupyter Notebook

```bash
jupyter notebook
```

5. Open `spam_classifier.ipynb` and run all cells.

# Common Issues

File not found

- Ensure the dataset is in the correct folder.

Encoding error

- Load the dataset using:

```python
encoding='latin-1'
```

Module not found

- Install the required libraries using pip.


# Contributing

Contributions are welcome for learning purposes.

# Author

Created by Dinesh Singh Dhami.

GitHub:
https://github.com/dineshsinghdhami

Email:
dineshdhamidn@gmail.com
