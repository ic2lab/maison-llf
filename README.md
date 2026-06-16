# Multimodal Forecasting of Recovery After Lower Limb Fracture

This repository contains the code and data used for the paper **"Multimodal Forecasting of Psychosocial and Functional Recovery in Older Adults After Lower Limb Fracture"**.

![Alt text](assets/pipeline.png)

## Abstract

Wearable and passive sensing technologies enable continuous monitoring of recovery after lower-limb fractures (LLF). However, existing approaches focus on concurrent outcome estimation rather than prospective prediction. We formulate rehabilitation monitoring as a temporal forecasting task using the MAISON-LLF dataset, predicting future Oxford Hip Score (OHS) and Social Isolation Score (SIS) assessments from prior multimodal sensor observations. We propose a multi-task GRU-based forecasting framework with SHAP-guided feature selection, learnable feature gates, masked sequence handling, and task-specific recency-aware attention. Experiments on 18 community-dwelling older adults with four biweekly assessments per participant show that joint OHS and SIS prediction improves generalization over independently trained single-task baselines, particularly for OHS total-score forecasting and SIS correlation-based performance. However, SIS prediction remains less well calibrated, reflecting the difficulty of forecasting psychosocial outcomes from a small heterogeneous cohort. Overall, the results demonstrate the feasibility of prospective functional and psychosocial recovery forecasting from longitudinal multimodal sensing data.

## Repository Structure

```text
.
├── data/
│   ├── maison-llf-features.csv              # Daily multimodal sensor features and clinical labels
│   ├── maison-llf-demographics.csv          # Static participant demographic variables
│   └── maison-llf-feature-descriptions.xlsx # Feature descriptions
├── eda_result/
│   ├── age_by_sex_boxplot.png
│   └── age_distribution.png
├── eda_maison_llf.ipynb                     # Exploratory data analysis
├── shap_feature_importance.ipynb            # CatBoost SHAP feature ranking
├── feature_grid_search.py                   # Grid search over SHAP-selected feature counts
├── gru_forecasting_model.ipynb              # Multi-task GRU forecasting model
├── single_output_gru.ipynb                  # Single-task SIS-only and OHS-only models
└── requirements.txt
```

## Setup

Create and activate a Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
