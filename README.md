# Perceptron from scratch

A perceptron in NumPy, trained on the Wisconsin breast cancer data (30 features) with a 67/33 train/test split. Machine learning course assignment.

| Variant | Test accuracy |
|---|---|
| Raw features | 43.1% |
| Rows shuffled | 86.2% |
| Features normalised | 93.1% |
| Feature order shuffled | 58.0% (invalid) |

The last variant was meant to shuffle columns, but the code shuffles rows without their labels, so its number means nothing. Column order should not affect a perceptron.

Notebook: `Perceptron_Algorithm/ML_Test_2.ipynb`. The CSV path in it is absolute, so change it before running.
