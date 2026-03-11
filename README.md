# NLP-Sentiment-Analysis-on-Customer-Reviews
📌 Project Overview
This project performs Sentiment Analysis on customer reviews using Natural Language Processing (NLP) techniques and Machine Learning models.

The objective of this project is to automatically classify reviews as Positive or Negative by analyzing the textual content.

Customer feedback contains valuable insights for businesses, but manually analyzing large amounts of reviews is difficult. Using NLP techniques, we can automatically process and analyze these reviews to determine customer sentiment.

📂 Dataset
The dataset contains customer reviews along with ratings.
Column	Description
Score	Rating given by customer
Summary	Review title
Text	Full review text

Sentiment labels are created using the rating score:
Score ≥ 3 → Positive
Score < 3 → Negative

🔄 Project Workflow
The project follows a typical NLP pipeline:
Data Collection
      ↓
Text Preprocessing
      ↓
Exploratory Data Analysis
      ↓
Feature Engineering
      ↓
Model Training
      ↓
Model Evaluation

🧹 Text Preprocessing
Text data is cleaned before training the model.
Steps performed:
✔ Convert text to lowercase
✔ Remove punctuation
✔ Remove stopwords
✔ Tokenization
✔ Clean unwanted characters

Example preprocessing function:
def clean_text(text):
    text = text.lower()
    text = re.sub('[^a-zA-Z]', ' ', text)
    words = text.split()
    words = [word for word in words if word not in stop_words]
    return " ".join(words)
📊 Exploratory Data Analysis

EDA was performed to understand patterns in the review data.
Visualizations include:
Sentiment distribution
Review length distribution
WordCloud visualization


⚙️ Feature Engineering
Text data is converted into numerical features using vectorization techniques.
1️⃣ Bag of Words (CountVectorizer)
Counts frequency of words in reviews.
2️⃣ TF-IDF Vectorization
Measures word importance relative to the dataset.

🤖 Machine Learning Models
Three models were trained and compared:
Model	Description
Logistic Regression	Linear model for classification
Naive Bayes	Popular algorithm for text classification
Random Forest	Ensemble learning model

Dataset split:
Training Data – 80%
Testing Data – 20%

📈 Model Evaluation
Models were evaluated using:
Accuracy Score
Confusion Matrix

Example evaluation code:
accuracy_score(y_test, y_pred)
Confusion Matrix helps evaluate classification performance.

🏆 Results
Model	Performance
Logistic Regression	Best Accuracy
Naive Bayes	Good Performance
Random Forest	Moderate Performance

Logistic Regression achieved the best performance for this dataset.

🛠 Technologies Used
Python
Pandas
NumPy
NLTK
Scikit-learn
Matplotlib
Seaborn
WordCloud

📁 Project Structure
NLP-Sentiment-Analysis
│
├── dataset
│   └── Reviews.csv
│
├── notebook
│   └── NLP_Reviews_Project.ipynb
│
├── images
│   └── wordcloud.png
│
└── README.md
🚀 Future Improvements



💡 Key Skills Demonstrated

✔ Natural Language Processing
✔ Text Preprocessing
✔ Feature Engineering
✔ Machine Learning
✔ Model Evaluation
✔ Data Visualization

Conclusion
This project demonstrates how Natural Language Processing can be used to analyze customer reviews and automatically classify their sentiment.
After preprocessing and vectorization, multiple machine learning models were trained and evaluated. Logistic Regression achieved the best performance for this dataset.
The project highlights the importance of text preprocessing, feature engineering, and model evaluation in building effective NLP models.
