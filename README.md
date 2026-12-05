# Deep Learning for NLP and Vision

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Notebooks](https://img.shields.io/badge/Jupyter-5_notebooks-F37626?logo=jupyter&logoColor=white)

Five TensorFlow/Keras projects covering recurrent models for text (LSTM and GRU) and convolutional models for images (a CNN built from scratch and transfer learning with MobileNetV2).

## Projects

| Notebook | Task | Model | Dataset | Saved results |
|---|---|---|---|---|
| `sentiment_lstm_gru.ipynb` | Tweet sentiment (binary) | LSTM vs GRU | [Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140) | Yes |
| `next_word_lstm_gru.ipynb` | Next-word prediction | LSTM vs GRU language model | *Pride and Prejudice* (Project Gutenberg) | Yes |
| `sign_language_cnn.ipynb` | ASL letter recognition (24 classes) | CNN from scratch | [Sign Language MNIST](https://www.kaggle.com/datasets/datamunge/sign-language-mnist) | No |
| `scene_classification_cnn.ipynb` | Natural scene classification (6 classes) | MobileNetV2 transfer learning | [Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification) | No |
| `weather_transfer_learning.ipynb` | Weather condition classification (11 classes) | MobileNetV2, frozen vs fine-tuned | [Weather Dataset](https://www.kaggle.com/datasets/jehanbhathena/weather-dataset) | No |

## Results

The sentiment and next-word notebooks include saved outputs. The three image notebooks are complete pipelines saved without outputs, so run them to reproduce their metrics.

### Tweet sentiment

Balanced 200,000-tweet subsample of the 1.6M-tweet dataset (160k train / 20k validation / 20k test), 20,000-word vocabulary, sequences of 25 tokens.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| LSTM | 0.788 | 0.798 | 0.772 | 0.785 | 0.869 |
| GRU | **0.793** | **0.807** | 0.772 | **0.789** | **0.876** |

Error analysis shows the error rate rising with tweet length, from 16.7% for 1-5 word tweets to 27.4% for tweets of 21+ words.

### Next-word prediction

Word-level model trained on the full text of *Pride and Prejudice* (122,175 tokens, 8-word context). The train / validation / test split is positional (80/10/10), so no window overlaps between splits.

| Model | Test loss | Perplexity | Top-1 accuracy | Top-3 accuracy |
|---|---|---|---|---|
| LSTM | 5.44 | 230.9 | 13.1% | 24.0% |
| GRU | **5.40** | **222.2** | **13.4%** | **24.7%** |

Greedy multi-word generation drifts into repetition after a few words, which the notebook discusses along with ideas such as beam search, temperature sampling and pretrained embeddings.

## Engineering practices

- In the text notebooks, the data is split before the tokenizer is fitted, so no vocabulary information leaks from validation or test data.
- Early stopping on validation loss, with the best weights restored.
- Metrics beyond accuracy: precision, recall, F1, ROC-AUC, perplexity, top-k accuracy, confusion matrices and error analysis.
- Trained models are saved together with their tokenizer or label mapping so they can be reloaded for inference.

## Project structure

```
deep-learning-nlp-and-vision-notebooks/
├── sentiment_lstm_gru.ipynb
├── next_word_lstm_gru.ipynb
├── sign_language_cnn.ipynb
├── scene_classification_cnn.ipynb
├── weather_transfer_learning.ipynb
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/Mark-be4o/deep-learning-nlp-and-vision-notebooks.git
cd deep-learning-nlp-and-vision-notebooks
pip install -r requirements.txt
jupyter notebook
```

Datasets are not included. Download each one from the Kaggle link above and set the data path at the top of the notebook (`DATA_PATH` or `DATA_DIR`). The next-word notebook downloads its text from Project Gutenberg automatically. A GPU is recommended for the image notebooks (Google Colab works well).

## License

MIT, see [LICENSE](LICENSE).

## Author

Mark Ayman · [GitHub](https://github.com/Mark-be4o)
