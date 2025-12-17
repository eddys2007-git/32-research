# 32. Explainable Transfer Learning for Cross-Market Financial Forecasting

This repository contains the data, scripts, and summary results used in the study **“Explainable Transfer Learning for Cross-Market Financial Forecasting”**.
The materials are provided to support transparency, reproducibility, and further research.

---

## Repository Structure

The repository is organized into three main components:

```
.
├── dataset.zip
├── scripts.zip
├── summary_results.zip
└── README.md
```

### 1. `dataset.zip`

This archive contains the datasets used in the empirical analysis, including:

* Daily financial market data for developed and emerging markets
* Macroeconomic variables (e.g., interest rates, oil prices, volatility indices)
* Preprocessed time series aligned for model training and evaluation

All data are provided at a daily frequency and correspond to the study period **2005–2023**.

---

### 2. `scripts.zip`

This archive includes the source code used to conduct the experiments, such as:

* Data preprocessing and feature engineering scripts
* LSTM model implementation
* Transfer learning (pretraining and fine-tuning) procedures
* Evaluation and validation routines
* Explainable AI (SHAP and Integrated Gradients) analysis

The scripts are written in Python and were developed using **TensorFlow 2.x** and standard scientific computing libraries.

---

### 3. `summary_results.zip`

This archive contains summarized outputs from the experiments, including:

* Forecasting performance metrics (RMSE, MAE, directional accuracy)
* Economic evaluation results (Sharpe ratio, maximum drawdown)
* Robustness and regime-based analysis summaries
* Feature attribution summaries from SHAP and Integrated Gradients

These results correspond to the tables and figures reported in the manuscript.

---

## Reproducibility Notes

* All experiments were conducted using daily data and an expanding/rolling window evaluation framework.
* Hyperparameter selection and validation procedures are described in detail in the manuscript.
* The provided scripts are sufficient to reproduce the main results reported in the paper, subject to data availability and computational resources.

---

## Usage

1. Download and extract `dataset.zip`, `scripts.zip`, and `summary_results.zip`.
2. Follow the execution order described in the manuscript methodology section.
3. Adjust file paths as needed based on your local environment.

---

## Citation

If you use this repository or its contents in your research, please cite the corresponding paper:

> *Explainable Transfer Learning for Cross-Market Financial Forecasting*, forthcoming.

---

## Contact

For questions, clarifications, or requests for additional materials, please contact the corresponding author via GitHub or through the manuscript correspondence details.
