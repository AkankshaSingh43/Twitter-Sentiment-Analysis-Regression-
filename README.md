#Twitter Sentiment Analysis (Regression)

This project analyzes tweets and predicts their sentiment using machine learning. It uses Natural Language Processing (NLP) techniques to clean and process text data and applies a regression-based model for prediction.
**Features**
Downloaded dataset using Kaggle API
Preprocessed tweets (removed links, mentions, punctuation, numbers)
Applied tokenization, stopword removal, and stemming
Converted text into numerical form using TF-IDF
Trained model using Logistic Regression
Tuned model using GridSearchCV
Evaluated model using accuracy score
**📂 Dataset**
Dataset: Sentiment140 (Kaggle)
Contains 1.6 million tweets
Labels:
0 → Negative
1 → Positive
**🛠️ Technologies Used**
Python
Pandas, NumPy
NLTK
**⚙️ Project Workflow**
Data Collection
Dataset downloaded using Kaggle API
Data Preprocessing
Removed URLs, hashtags, mentions
Tokenization
Stopword removal
Stemming
Feature Extraction
TF-IDF Vectorization
Model Training
Logistic Regression
Hyperparameter Tuning
GridSearchCV used to find best parameters
Evaluation
Accuracy score calculated
**📈 Results**
Model trained on large dataset (1.6M tweets)
Achieved good accuracy after tuning
Shows effectiveness of NLP + ML for sentiment prediction
