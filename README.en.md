# ❤️ Cardiac mortality prediction with a neural network

[Versión en español](README.md)

Binary classification on 299 clinical records (298 after dropping a row with nulls). The most important part of the project is the **data audit**.

## The finding: data leakage
`tension` (blood pressure) and `fumador` (smoker) fully determine `fallecimiento` (death) in this dataset: each of their categories corresponds to a single outcome. With them, the model reached an unrealistic 100%, so they were removed before training.

![Correlations](images/correlaciones.png)

## Process
1. Unification of inconsistent values (`Si`/`Sí`/`1`, `Hombre`/`Man`/`masculino`)
2. Detection and removal of leaking variables
3. Stratified 80/20 split and `StandardScaler` fitted on train only
4. Network with one hidden layer of 24 neurons (ReLU) and sigmoid output, 289 parameters
5. Class weights to compensate for the imbalance (32% deaths)
6. Threshold of 0.35 to prioritise recall

## Results (60 patients)
| Threshold | Accuracy | Precision (death) | Recall (death) |
|---|---|---|---|
| 0.50 | 76.7% | – | – |
| 0.35 | 73.3% | 0.57 | 0.68 |

With the 0.35 threshold, 13 of the 19 deaths are detected.

![Confusion matrix](images/matriz_confusion_test.png)

## Limitations
- The test set was also used in `EarlyStopping`, so the metrics may be optimistic.
- `seguimiento` (follow-up time) may not be known when making a real prediction.
- The sample is small. Educational project, **not a clinical tool**.

## How to run it
The notebook is set up for Google Colab: run it and upload `historial_clinico.csv` when asked.
