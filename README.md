# Explainable Cross-Dataset Network Intrusion Detection

Official research repository for the manuscript:

**"Explainable Cross-Dataset Network Intrusion Detection: Comparative Evaluation of Machine-Learning and Deep-Learning Models for Previously Unseen Attacks."**

## Research Overview

This repository provides the research code and experimental materials associated with the comparative evaluation of machine-learning and deep-learning models for network intrusion detection, cross-dataset generalisation, previously unseen attack screening and explainable artificial intelligence.

The study investigates the performance of five classification models using different feature configurations and evaluates their ability to generalise across independent network traffic datasets.

## Download Research Code and Experimental Results

**All research code and supporting experimental outputs have been uploaded as ZIP files under the GitHub Releases section.**

### [Click Here to Access All Releases( All code is uploaded in Release section 66 Features ,40 Features ,20 Feature etc](https://github.com/shahabkhan9380900/Explainable-Cross-Dataset-Network-Intrusion-Detection/releases)

Each release contains research materials associated with a specific experimental configuration.

| Release | Description |
|---|---|
| 66-Feature Configuration – Research Code and Experimental Outputs | Supplementary experiments using 66 network traffic features |
| 40-Feature Configuration – Complete Research Code and Experimental Results | Primary experimental analysis using 40 selected features |
| 20-Feature Configuration – Research Code and Experimental Results | Reduced feature set experiments |
| Port Feature Ablation Experiments – 38 and 39 Feature Configurations | Individual and combined removal of source and destination ports |

### How to Download

1. Open the [Releases](https://github.com/shahabkhan9380900/Explainable-Cross-Dataset-Network-Intrusion-Detection/releases) section.
2. Select the required experimental configuration.
3. Expand the **Assets** section.
4. Download the corresponding research ZIP file.
5. Extract the ZIP file to access the research code and experimental outputs.

## Models Evaluated

- XGBoost
- Random Forest
- LightGBM
- Multilayer Perceptron (MLP)
- Transformer

## Datasets

The following publicly available benchmark datasets were used:

- [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) – Model training and held-out testing.
- [CSE-CIC-IDS2018](https://www.unb.ca/cic/datasets/ids-2018.html) – Independent external evaluation without retraining.

## Feature Configurations

| Configuration | Number of Features | Purpose |
|---|---:|---|
| Extended feature set | 66 | Supplementary comparative analysis |
| Primary feature set | 40 | Main experimental evaluation |
| Reduced feature set | 20 | Feature reduction analysis |
| Without destination port | 39 | Port feature ablation |
| Without source port | 39 | Port feature ablation |
| Without both ports | 38 | Combined port feature ablation |

## Research Methodology

- Network traffic data preprocessing
- Duplicate removal and missing value handling
- Stratified training and testing split
- Correlation-based feature filtering
- Random Forest-based feature selection
- Multiclass network intrusion classification
- Cross-dataset performance evaluation
- Confidence-based rejection analysis
- Port feature ablation experiments
- Global and local SHAP explanations
- Comparative performance analysis

## Primary Experimental Results

The 40-feature configuration represents the primary experimental analysis.

### CICIDS2017 Held-Out Test Performance

| Model | Accuracy | Weighted F1-Score |
|---|---:|---:|
| XGBoost | 99.91% | 99.92% |
| Random Forest | 99.82% | 99.85% |
| Transformer | 99.31% | 99.21% |
| MLP | 79.19% | 84.59% |
| LightGBM | 77.92% | 76.30% |

### Previously Unseen Attack Screening

The 40-feature XGBoost model rejected 74.97% of previously unseen attack samples at a confidence threshold of 0.50.

Confidence-based rejection is investigated as an exploratory screening mechanism. Low prediction confidence alone cannot establish that a network flow represents a previously unknown attack.

## Explainable Artificial Intelligence

SHapley Additive exPlanations (SHAP) were applied to the XGBoost model to examine global and local feature contributions and improve the interpretation of individual classification decisions.

## Research Limitations

The 40-feature configuration was selected for the primary analysis because of the availability of more complete experimental records and model predictions.

The 20-feature and 66-feature configurations are provided as supplementary experimental analyses due to limitations associated with checkpoint selection and archived prediction availability.

## Research Transparency and Reproducibility

The research materials are publicly shared to facilitate scientific transparency, independent evaluation, reproducibility and further research in machine-learning and deep-learning-based network intrusion detection.

Researchers interested in reproducing the experiments are encouraged to download the corresponding ZIP files from the Releases section.

## Author

**Shahab Khan**

MS Cyber Security  
Muslim Youth University  
Islamabad, Pakistan

GitHub: [@shahabkhan9380900](https://github.com/shahabkhan9380900)

## Citation

If you use these research materials in your academic work, please acknowledge the following manuscript:

Shahab Khan, "Explainable Cross-Dataset Network Intrusion Detection: Comparative Evaluation of Machine-Learning and Deep-Learning Models for Previously Unseen Attacks."

## Access Research Materials

**[Download All Research Code and Experimental Results](https://github.com/shahabkhan9380900/Explainable-Cross-Dataset-Network-Intrusion-Detection/releases)**
