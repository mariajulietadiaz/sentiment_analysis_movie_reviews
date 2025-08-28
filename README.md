# Sentiment Analysis of IMDB Movie Reviews

This project focuses on sentiment analysis using a dataset of IMDB movie reviews. The goal is to classify each review as **positive** or **negative** based on the sentiment expressed in the text. The project demonstrates how to preprocess text data, extract features, and build predictive models for natural language processing tasks.

## Project Overview

The project is organized as a Jupyter Notebook and follows a structured workflow:

### 1. Importing Libraries
All required Python libraries for data processing, visualization, and modeling are imported.

### 2. Loading Dataset
The IMDB movie reviews dataset is loaded and converted into a DataFrame for analysis.

### 3. Exploring Data
- Check for missing or duplicate entries.
- Understand dataset characteristics (review lengths, distribution, etc.).

### 4. Visualizations
- Review sizes and distributions.
- Word clouds for positive and negative reviews.
- Analysis of high-frequency and low-frequency words.
- Exploration of top n-grams (unigrams, bigrams, trigrams).

### 5. Data Preprocessing
- Text cleaning and normalization.
- Extraction of important words (unigrams, bigrams, trigrams).
- Adjective extraction for sentiment-specific analysis.
- Splitting data into training and testing sets.
- Validation corpus creation.

### 6. Vectorization
- Bag of Words (BOW)
- Term Frequency-Inverse Document Frequency (TF-IDF)
- Word Embeddings using Word2Vec

### 7. Predictive Modelling
Multiple machine learning models are trained and compared:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Stochastic Gradient Descent (SGD)
- Multinomial Naive Bayes
- Support Vector Machines (SVM)
- Multilayer Perceptron (MLP)
- Random Forest
- AdaBoost
- XGBoost
- Voting Classifier (Ensemble)

### 8. Neural Network
- Training a neural network with BOW and TF-IDF features.
- Plotting loss and accuracy metrics.

### 9. Testing on New Reviews
- Evaluate the trained models on new, unseen movie reviews.

### 10. Conclusion

