# Deep Learning Nlp And Vision Notebooks

Deep learning notebooks: LSTM/GRU text models and CNN image classifiers.

## What it does

Five TensorFlow/Keras notebooks. Tweet sentiment with LSTM and GRU, next-word prediction with LSTM and GRU, sign language letter recognition with a CNN built from scratch, natural scene classification, and weather condition classification with transfer learning.

## Files

- `sentiment_lstm_gru.ipynb`
- `next_word_lstm_gru.ipynb`
- `sign_language_cnn.ipynb`
- `scene_classification_cnn.ipynb`
- `weather_transfer_learning.ipynb`

## Tools

TensorFlow/Keras, scikit-learn, pandas, numpy, matplotlib, seaborn

## Dataset

[Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140), [Sign Language MNIST](https://www.kaggle.com/datasets/datamunge/sign-language-mnist), [Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification), [Weather Dataset](https://www.kaggle.com/datasets/jehanbhathena/weather-dataset) on Kaggle; Pride and Prejudice text from Project Gutenberg (GITenberg) for next-word prediction

The dataset is not included in this repo.

## Results

From the saved notebook outputs:

Sentiment (1.6M tweets subset): GRU accuracy 0.793, F1 0.789, AUC 0.876; LSTM accuracy 0.788, F1 0.785. Next-word GRU: perplexity 222, top-3 accuracy 0.247.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Install dependencies: `pip install -r requirements.txt`.
3. Download the dataset from the link above (some notebooks fetch it with `kagglehub`, which asks for Kaggle credentials) and update the data path if needed.
4. Run all cells.

## Author

Mark Ayman
