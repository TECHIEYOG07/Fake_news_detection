

[README.md](https://github.com/user-attachments/files/37048232/README.md)
# Fake News Detection

A machine learning project that classifies news text as **fake** or **real**.

## How it works

1. **Cleaning:** removes duplicates, punctuation, numbers, URLs, non-ASCII characters and English stopwords.
2. **Features:** converts the article text into TF-IDF vectors.
3. **Models:** trains Multinomial Naive Bayes and Logistic Regression on an 80/20 train-test split.
4. **Prediction:** takes a headline from the user and shows the predicted class with probabilities.

## Result

Logistic Regression reached **98.38% accuracy** on the test set.

## Dataset

The notebook reads `news_dataset.csv` (not included), made by combining `Fake.csv` and `True.csv` and removing the opening "(Reuters)" tag from real articles. It has the columns `title`, `text`, `subject`, `date` and `label` (0 = fake, 1 = real). The structure matches the [ISOT Fake News Dataset](https://onlineacademiccommunity.uvic.ca/isot/?p=457) from the University of Victoria.

## Tools

Python, Pandas, NumPy, NLTK, Scikit-learn, Google Colab

## Run it

1. Open `Fake_news.ipynb` in Google Colab or Jupyter.
2. Place `news_dataset.csv` in the working folder.
3. Run the cells and enter a headline when asked.

## Limitations

- The model learns writing patterns. It does not check facts.
- It is trained on full articles, so predictions on short headlines may be unreliable.
- Other source clues may remain in the articles, so accuracy on news from new sources is likely lower.
