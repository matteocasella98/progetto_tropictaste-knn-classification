# TropicTaste | Fruit classification with KNN

[View notebook](fruit_classification.ipynb) · [Open in Colab](https://colab.research.google.com/github/matteocasella98/progetto_tropictaste-knn-classification/blob/main/fruit_classification.ipynb)

Can five physical measurements distinguish apples, bananas, oranges, grapes and kiwis? The selected classifier correctly labelled **92 of 100 held-out fruits**. Five of the eight errors were kiwis or apples classified as oranges.

## From measurements to predictions

[fruits.csv](fruits.csv) contains 500 rows, equally distributed across five classes. Each row gives weight, diameter, length, skin hardness and sweetness. The notebook reads the CSV from this repository over HTTPS.

1. Inspect missing values, duplicates, class balance and feature distributions. **40 hardness readings exceed the stated maximum of 10.** The analysis keeps the recorded values. Check the measurement scale before using the model elsewhere.
2. Reserve 20 examples per class for testing. Use the other 400 for model selection.
3. Fit a standard scaler inside each cross-validation fold so that large units such as grams do not dominate distance. Compare Euclidean and Manhattan distance for odd values of k from 1 to 15.
4. Evaluate the selected pipeline on the held-out set and inspect errors against feature plots.

| Configuration | Accuracy |
| --- | ---: |
| Five-fold stratified validation, k = 5, Euclidean | 93.25% |
| Held-out test set | 92.00% |

The next experiment would compare the current results with a version using verified hardness values, keeping the split fixed.

## Run locally

From the repository directory, use Python 3 in a fresh virtual environment.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab fruit_classification.ipynb
```

In Colab, run the cells in order. The original comments and examples are in Italian. The reported scores come from the saved notebook outputs. Package versions and remote data may change.

Matteo Casella · ProfessionAI coursework · AI Engineering track

Original project title in Italian — Classificazione di frutti esotici con K-Nearest Neighbors.
