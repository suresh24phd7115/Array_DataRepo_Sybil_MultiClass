# Leakage-Free Multiclass Detection of Sybil Attack Variants in VANETs

Code and data for the paper:

> **Leakage-Free Multiclass Detection of Sybil Attack Variants in VANETs Using Receiver-Observable Behavioural and Replay Features**
> Suresh Reddy Vanga, Ganesh Reddy Karri
> School of Computer Science and Engineering (SCOPE), VIT-AP University, Amaravati, India
> *Submitted to Array (Elsevier).*

## Overview

Machine learning detectors for Sybil attacks in vehicular ad hoc networks (VANETs) often report near-perfect accuracy on the VeReMi Extension dataset. Many of these results use random message-level splits, where messages from the same vehicles appear in both training and test data, and identifier fields (`sender`, `senderPseudo`, `messageID`) can let a model recognise attackers instead of attack behaviour.

This repository contains the full experimental pipeline that:

1. **Quantifies identifier leakage.** With identifiers and a random split, a Random Forest reaches a macro-F1 of 0.92. Without identifiers and on unseen vehicles, it drops to 0.52.
2. **Proposes 18 receiver-observable features**, computed per pseudonym without true vehicle identities:
   - *Behavioural*: inter-message time, distance moved, position–speed plausibility error, speed and heading changes, pseudonym age
   - *Replay-match*: whether the same position and speed were announced earlier under a different pseudonym
   - *Message-rate*: messages per pseudonym in the last 1 s and 5 s, and inter-message statistics
3. **Evaluates with a leakage-free protocol**: vehicle-disjoint, class-stratified splits, with the configuration chosen on a separate validation set and results repeated over 5 random splits.

## Main results (5 vehicle-disjoint splits)

| Model | Accuracy | Macro-F1 | Inference (ms/msg) |
|---|---|---|---|
| **Proposed (Random Forest + engineered features)** | **97.42 ± 0.34%** | **0.892 ± 0.009** | 0.032 |
| LightGBM | 97.06 ± 0.33% | 0.881 ± 0.013 | 0.114 |
| XGBoost | 96.96 ± 0.32% | 0.880 ± 0.013 | 0.040 |
| Hard voting | 96.37 ± 0.59% | 0.856 ± 0.015 | 0.492 |
| Stacking ensemble | 95.04 ± 0.45% | 0.843 ± 0.018 | 0.485 |
| AdaBoost | 88.74 ± 3.51% | 0.787 ± 0.038 | 0.028 |

The proposed model achieves the highest macro-F1 in all five splits. SHAP analysis shows a distinct feature signature for each Sybil variant.

## Classes

| Class | Attack |
|---|---|
| 0 | Genuine |
| 16 | Grid Sybil |
| 17 | Data Replay Sybil |
| 18 | DoS Random Sybil |
| 19 | DoS Disruptive Sybil |

## Repository contents

| File | Description |
|---|---|
| `Sybil_Detection_Final_Pipeline.ipynb` | Complete pipeline: feature engineering, leakage analysis, configuration selection, baselines, ablation, SHAP and robustness |
| `All_Class0and16,17,18,19.zip` | The dataset (`All_Class0and16,17,18,19.zip`) is hosted on Zenodo; see the [Data](#data) section for the download link.|
| `results/` | CSV results and figures (PNG, 300 dpi) produced by the notebook |

## How to run

1. Open the notebook in Google Colab or Jupyter (Python 3.10+).
2. Install dependencies (the first cell does this in Colab):
   ```bash
   pip install pandas numpy scikit-learn imbalanced-learn xgboost lightgbm shap matplotlib seaborn
   ```
   TensorFlow is needed only for the optional CNN-LSTM baseline.
3. In the configuration cell, set `DATA_PATH` to the location of the CSV file and `RESULTS_DIR` to an output folder.
4. Run all cells. Each part saves its tables (CSV) and figures (PNG, 300 dpi) to `RESULTS_DIR`.

Runtime on a Colab CPU is about 2–3 hours for Parts 1–8. The AdaBoost baseline takes about 40 minutes per split.

## Data

The data used in this work are a subset of the **VeReMi Extension** dataset (Kamel et al., 2020),
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Download:** https://doi.org/10.5281/zenodo.24744834
(unzip `All_Class0and16,17,18,19.zip` next to the notebook before running it)

**Changes made:** we kept only the genuine class (0) and the four Sybil classes (16, 17, 18, 19)
and combined them into a single CSV file (748,438 messages).

Original dataset: https://doi.org/10.5281/zenodo.20090854

Please cite the original dataset if you use it:

> J. Kamel, M. Wolf, R.W. van der Heijden, A. Kaiser, P. Urien, F. Kargl, "VeReMi Extension: A dataset for comparable evaluation of misbehavior detection in VANETs," in *Proc. IEEE ICC 2020*, pp. 1–6. https://doi.org/10.1109/ICC40277.2020.9148873

## Citation

If you use this code, please cite our paper (citation details will be updated after publication):

```bibtex
@article{vanga2026sybil,
  title   = {Leakage-Free Multiclass Detection of Sybil Attack Variants in VANETs Using Receiver-Observable Behavioural and Replay Features},
  author  = {Vanga, Suresh Reddy and Karri, Ganesh Reddy},
  journal = {Array},
  note    = {Under review},
  year    = {2026}
}
```

## License

The code is released under the MIT License. The data remain subject to the license of the original VeReMi Extension dataset.

## Contact

Suresh Reddy Vanga: suresh.24phd7115@vitap.ac.in
