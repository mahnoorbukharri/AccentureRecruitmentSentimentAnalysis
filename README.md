# Accenture Recruitment Sentiment Analysis 😊😶☹️

**Accenture Recruitment Sentiment Analysis** is a natural language processing project that explores candidates' recruitment experiences and predicts whether written interview reviews reflect positive, neutral, or negative sentiment.

The project uses 720 Accenture candidate reviews from the [Debugging Hiring research dataset](https://github.com/MahnazBehroozi/DebuggingHiring).

## Project Goals

### 1. Exploratory Data Analysis

- **Recruitment Experience:** Examine how candidate sentiment varies across recruitment duration, interview difficulty, and offer outcomes.
- **Interview Topics:** Identify frequently discussed technical assessments, recruiter communication, and interview question topics.
- **Text Analysis:** Use word clouds and keyword analysis to identify words and themes associated with different sentiment ratings.

### 2. Sentiment Classification with Machine Learning

- **Text Preprocessing:** Clean interview descriptions, standardize sentiment labels, and remove duplicate or conflicting reviews, retaining 709 unique observations.
- **Feature Extraction:** Use TF-IDF to represent individual words and two-word phrases in interview descriptions.
- **Model Comparison:** Evaluate logistic regression, Naive Bayes, linear SVM, and random forest using five-fold stratified cross-validation.
- **Class Imbalance:** Account for the predominance of positive reviews (75% of labeled observations) through class weighting and macro F1-based model selection.

### 3. Model Evaluation and Prediction

- **Model Performance:** Achieve a held-out macro F1 score of 0.435 with class-weighted logistic regression, compared with 0.285 for the majority-class baseline.
- **Minority-Class Detection:** Identify approximately 31% of negative reviews, compared with 0% for the baseline, at the cost of lower overall accuracy.
- **Missing Ratings:** Apply the saved classification pipeline to eight reviews without sentiment labels.

### 4. Future Improvements

- Expand the number of labeled negative and neutral reviews.
- Explore pretrained language models to better distinguish neutral descriptions from explicitly positive or negative experiences.
- Evaluate model performance on recruitment reviews from other companies.

## Technologies

Python, pandas, scikit-learn, Matplotlib, WordCloud, Jupyter Notebook, joblib

---

The full analysis, visualizations, and model evaluation are available in the [Jupyter Notebook](accenture_recruitment_sentiment.ipynb).