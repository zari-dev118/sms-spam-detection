SMS Spam Detection 

A machine learning project for classifying SMS messages as Spam or Ham using Natural Language Processing (NLP) and TF-IDF feature extraction.

 Project Overview

This project explores how machine learning can identify unwanted SMS messages. It uses text preprocessing, TF-IDF vectorization, and classification models to distinguish spam messages from legitimate messages.

 Objectives

- Explore and clean the SMS dataset
- Analyze message characteristics
- Convert text into numerical features using TF-IDF
- Train and compare machine learning models
- Evaluate model performance
- Analyze classification errors

 Models Used

- Multinomial Naive Bayes
- Logistic Regression
- Baseline Classifier

The final model was selected using GridSearchCV with Spam F1-score as the optimization metric.

 Results

Best Model: Tuned Multinomial Naive Bayes

Metric| Score
Accuracy| 98.07%
Spam Precision| 95.87%
Spam Recall| 88.55%
Spam F1-score| 92.06%

 Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- Joblib

 Project Structure

sms-spam-detection/
│
├── Yet another copy of SMS_Spam_Detection_Final.ipynb
├── README.md
└── sms_spam_classifier.pkl

 How to Run

1. Download the notebook.
2. Open it using Google Colab or Jupyter Notebook.
3. Run the cells in order.
4. Follow the data loading and model training steps.

 Dataset

SMS Spam Collection Dataset.

The dataset contains SMS messages labeled as spam or ham.

 Limitations

- The dataset may not represent all modern SMS spam patterns.
- Model performance may vary on unseen real-world messages.
- Further evaluation on independent datasets is needed.

 Future Improvements

- Test additional machine learning algorithms.
- Explore advanced text representations.
- Evaluate the model on more diverse datasets.
- Improve performance on previously misclassified messages.

 Author

Zari

Computer Science Student

"GitHub Profile" (https://github.com/zari-dev118)

---

An educational machine learning project built to explore NLP and text classification.
 ## Installation
 Clone the repository:
 git clone https://github.com/zari-dev118/sms-spam-detection.git
cd sms-spam-detection


Install the required libraries:
pip install -r requirements.txt

## Loading the Trained Model
The trained model is saved as `sms_spam_classifier.pkl`.
Load it using Joblib:
import joblib

model = joblib.load("sms_spam_classifier.pkl")
The model includes both TF-IDF text vectorization and the trained Multinomial Naive Bayes classifier.
