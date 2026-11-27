# HyperCoar-DAM: A Robust Intrusion Detection System for Enhancing IIoT Networks Protection

Research code for HyperCoar-DAM, an intrusion detection system for Industrial IoT (IIoT) networks. This repository
holds one notebook, [`UNSW_MUL1.ipynb`](UNSW_MUL1.ipynb): a multi-class LSTM model on the
[UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) dataset that tells normal traffic apart from
each attack category.

## What the notebook does

1. Loads the preprocessed `bin_data.csv` and `multi_data.csv` (from Google Colab's `/content/`).
2. Splits and reshapes the features for a sequence model.
3. Trains a Keras `Sequential` model (LSTM, then Dense layers with Dropout) for multi-class classification.
4. Plots training curves and the confusion matrix, and reports test accuracy.

In the saved run, test accuracy was **0.9988**.

## Data

The CSVs aren't included here. They're produced by the preprocessing notebook in
[An-Intrusion-Detection-System-using-Deep-Learning-models-on-UNSW_NB15-dataset](https://github.com/AbiXnash/An-Intrusion-Detection-System-using-Deep-Learning-models-on-UNSW_NB15-dataset),
which also includes copies of them.

## Run it

Open `UNSW_MUL1.ipynb` in [Google Colab](https://colab.research.google.com/), upload the two CSVs, and run the
cells. To run it locally:

```bash
pip install tensorflow keras pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook UNSW_MUL1.ipynb   # change the /content/ paths first
```
