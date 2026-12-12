# News classification with NLP and deep learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pablillo77/nlp_and_deep_learning/blob/main/DS_NLP_DeepLearning_Final_Pablo_Gim%C3%A9nez.ipynb)

Final project for an NLP (natural language processing) and deep learning course: classify BBC news articles into five categories (business, entertainment, politics, sport, tech).

## What it does

1. **Text cleaning:** lowercasing, punctuation and stopword removal, tokenization with NLTK; word clouds per category.
2. **Sequence preparation:** Keras tokenizer and padded sequences.
3. **Models:** an LSTM (long short-term memory) network, tuned on layers, dropout and learning rate, and an LSTM-GRU hybrid for comparison.
4. **Evaluation:** precision, recall and confusion matrix on held-out articles.

## Result

The LSTM model reached about 93% precision with balanced recall across categories. The LSTM-GRU hybrid gave no improvement, but could save compute in production.

## Data

`bbc_text_cls.csv`: the public BBC News dataset from Kaggle (about 2,200 articles).

## Tech stack

Python, TensorFlow / Keras, NLTK, scikit-learn, pandas, Matplotlib, Seaborn, WordCloud.
