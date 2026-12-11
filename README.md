# Concrete Compressive Strength Prediction with an Artificial Neural Network

A feed-forward neural network in PyTorch predicts concrete compressive strength (MPa) from eight mix and age features of the UCI Concrete Compressive Strength dataset.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

Concrete compressive strength depends on the mix proportions and the age of the sample. This project trains a feed-forward neural network in PyTorch to predict strength in megapascals from eight mix and age features of the UCI Concrete Compressive Strength dataset (1,030 rows; 992 after merging duplicate mixes). Duplicate mixes were merged before splitting to prevent leakage, and inputs were standardised on the training set only. Experiments compared depth and width, activation, optimiser and learning rate, batch size and number of epochs. The selected network (three hidden layers of 64 units, ReLU, Adam) reached a test MAE of 3.403 ± 0.123 MPa, RMSE of 4.512 ± 0.108 MPa and R² of 0.932 ± 0.003 over three seeds, with a 70 / 15 / 15 split and the test set used once. The model was evaluated only on this dataset.

## Problem statement

The task is regression: predict compressive strength (MPa) of a concrete sample from its cement, blast furnace slag, fly ash, water, superplasticiser, coarse and fine aggregate content and its age in days.

## Dataset

UCI Concrete Compressive Strength (Yeh, 1998) [1]: 1,030 rows and 8 features; 992 rows after merging duplicate mixes. The notebook downloads it with `ucimlrepo` (UCI dataset id 165). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data is not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- Duplicate mixes merged before splitting to prevent leakage; inputs standardised on the training set.
- Feed-forward network in PyTorch, with experiments on depth and width, activation, optimiser and learning rate, batch size and number of epochs.
- Selected: three hidden layers of 64 units, ReLU, Adam (learning rate 0.001), batch size 32, early stopping (patience 30).

## Evaluation protocol

70 / 15 / 15 train / validation / test split (694 / 149 / 149 rows); the test set was used once; three seeds. Metrics: MAE, RMSE and R² in MPa.

## Results

Cell numbers count from 1.

Table 1. Results on held-out data, copied from the saved notebook outputs.

| Model | Result | Notebook cell |
|---|---|---|
| ANN (64, 64, 64), ReLU | MAE 3.403 ± 0.123, RMSE 4.512 ± 0.108, R² 0.932 ± 0.003 (mean ± SD over 3 seeds) | 26 |

![Concrete strength](figures/concrete_actual_vs_predicted_test.png)

Figure 1. Predicted against actual values and residuals on the test set (seed 42, cell 27).

Not re-run on 11 Dec 2026: the UCI download host could not be reached from the checking environment. Results are from the saved run in Google Colab.

## Discussion and limitations

- The model was evaluated only on this dataset and is not validated on other mixes or laboratories.
- Three seeds give a small estimate of variation between runs.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_concrete_strength_ann_regression.ipynb` from top to bottom. The notebook downloads its data automatically and runs on a laptop CPU.

## Project structure

```
concrete-strength-ann-regression/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_concrete_strength_ann_regression.ipynb
├── data/
│   └── README.md
├── figures/
└── results/
    └── metrics.md
```

## References

1. Yeh, I. (1998). *Concrete Compressive Strength* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67
2. Yeh, I.-C. (1998). Modeling of strength of high-performance concrete using artificial neural networks. *Cement and Concrete Research, 28*(12).

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). The UCI dataset keeps its own licence (CC BY 4.0) and is not included here.
