# Machine Learning-Based Detection of 5G Network Performance Degradation

## Capstone Assignment 20.1: Initial Report and Exploratory Data Analysis

## Project Overview

This capstone project investigates whether machine learning can identify 5G network performance degradation using telecom KPIs such as RSRP, SINR, throughput, call drop rate, latency, CQI, BLER, HARQ NACK rate, PRB utilization, and UE speed.

The original capstone direction focused on using supervised machine learning to enhance 5G NR link adaptation by predicting optimal MCS under changing channel conditions. For Assignment 20.1, the project is scoped to an initial exploratory analysis and baseline anomaly detection/classification model using related 5G radio and performance KPIs.

## Business Understanding

5G networks are highly dynamic. Radio quality, mobility, load, interference, and retransmission behavior can change quickly and impact user experience. Traditional threshold-based monitoring may identify severe failures but can miss early warning patterns across multiple KPIs.

The business goal of this project is to determine whether machine learning can detect network degradation patterns earlier and more consistently than manual KPI inspection. This can help network engineering teams prioritize troubleshooting, improve customer experience, and reduce service-impacting events.

## Research Question

Can machine learning detect anomalous 5G network performance conditions using KPIs such as RSRP, SINR, throughput, call drop rate, latency, CQI, BLER, HARQ NACK rate, PRB utilization, and UE speed?

## Dataset

The dataset used in this initial report is a simulated 5G KPI dataset based on telecom performance behavior. It contains normal and degraded network samples.

Key variables include:

- `RSRP_dBm`
- `SINR_dB`
- `Throughput_Mbps`
- `CallDropRate`
- `Latency_ms`
- `PRB_Utilization_pct`
- `UE_Speed_kmph`
- `CQI`
- `BLER`
- `HARQ_NACK_Rate`
- `Anomaly`

The target variable is `Anomaly`, where:

- `0` = Normal network condition
- `1` = Degraded/anomalous network condition

## Repository Structure

```text
Capstone_20_1_5G_KPI_EDA/
├── README.md
├── data/
│   └── fiveg_kpi_capstone_dataset.csv
├── notebooks/
│   └── capstone_20_1_initial_report_eda.ipynb
├── images/
└── requirements.txt
```

## Notebook

[Open the Jupyter notebook](notebooks/capstone_20_1_initial_report_eda.ipynb)

## Initial Findings

The exploratory analysis shows that degraded network samples are associated with:

- Lower RSRP and SINR values
- Lower throughput
- Higher call drop rate
- Higher latency
- Higher BLER and HARQ NACK rate
- Higher PRB utilization
- Higher mobility conditions in some samples

The correlation analysis suggests that SINR and RSRP are positively related to throughput, while call drop rate, latency, BLER, and HARQ NACK rate are associated with degraded network behavior.

## Baseline Model

A Random Forest classifier was used as the baseline model for Assignment 20.1. The model predicts whether a sample represents normal or degraded network behavior.

The primary evaluation metric is recall for the anomaly class. Recall is important because missing a degraded network condition can lead to poor customer experience and delayed troubleshooting.

## Next Steps for Final Capstone

In Module 24, the project can be extended by:

- Comparing multiple models such as Logistic Regression, Random Forest, Gradient Boosting, and XGBoost
- Adding cross-validation
- Performing GridSearchCV hyperparameter tuning
- Comparing model results with a threshold-based baseline
- Improving feature engineering around radio quality, retransmission behavior, load, and mobility
- Translating technical findings into executive recommendations
