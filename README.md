Fake News Detection

A machine learning project that classifies news text as fake or real.

How it works
Cleaning: removes duplicates, punctuation, numbers, URLs, non-ASCII characters and English stopwords.
Features: converts the article text into TF-IDF vectors.
Models: trains Multinomial Naive Bayes and Logistic Regression on an 80/20 train-test split.
Prediction: takes a headline from the user and shows the predicted class with probabilities.
Result

Logistic Regression reached 97.08% accuracy on the test set.

Dataset

The notebook reads news_dataset.csv, which is not included in this repository. It has the columns title, text, subject, date and label (0 = fake, 1 = real). The structure matches the ISOT Fake News Dataset from the University of Victoria.

Tools

Python, Pandas, NumPy, NLTK, Scikit-learn, Google Colab

Run it
Open Fake_news.ipynb in Google Colab or Jupyter.
Place news_dataset.csv in the working folder.
Run the cells and enter a headline when asked.
Limitations
The model learns writing patterns. It does not check facts.
It is trained on full articles, so predictions on short headlines may be unreliable.
Source clues such as "Reuters" in real articles can make the accuracy look higher than it would be on new data.
