# ML\_shear\_MCO\_beams

\# ML surrogate models for shear capacity of MCO beams



This repository contains the data and code used in the study on predicting the ultimate shear capacity of cold formed steel Modular Construction Optimised (MCO) beams using explainable machine learning models trained on a validated finite element dataset.



\## Contents

\- `python code + database/`  

&nbsp; Scripts for training and evaluating machine learning models, generating figures, and computing uncertainty metrics.

\- `output figs/`  

&nbsp; Exported figures used in the manuscript.

\- `artifacts/`  

&nbsp; Intermediate outputs and tables (model performance, confidence intervals, design factors).

\- `LICENSE`  

&nbsp; License information for reuse.



\## Data

The dataset is provided in `Data.xlsx` and includes the input variables and target ultimate shear capacity.



Inputs:

\- Hw

\- Wf

\- Df

\- t

\- fy



Target:

\- Vu (ultimate shear capacity)



\## Requirements

Python 3.10 or newer is recommended.



Key packages:

\- numpy, pandas, scipy

\- scikit learn

\- optuna

\- catboost

\- xgboost

\- lightgbm

\- shap

\- matplotlib



Install with:

```bash

pip install -r requirements.txt





