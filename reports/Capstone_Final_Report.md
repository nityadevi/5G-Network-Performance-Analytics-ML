# Capstone Project Final Report

## Machine Learning-Based Detection of 5G Network Performance Degradation Using Telecom KPIs

### 1. Define the Problem Statement

5G networks are highly dynamic and generate large volumes of performance data. Network degradation can occur due to poor radio quality, interference, mobility, congestion, retransmissions, or high resource utilization. Traditional monitoring often relies on fixed thresholds for individual KPIs, but real performance problems may appear as a combination of several KPI changes.

The goal of this machine learning solution is to detect whether a 5G network condition is normal or degraded using telecom KPIs. The benefit is earlier detection, faster troubleshooting, improved user experience, and reduced manual KPI analysis.

### 2. Model Outcomes or Predictions

This project uses supervised binary classification. The model predicts `0` for normal network condition and `1` for degraded or anomalous network condition.

### 3. Data Acquisition

The project uses a simulated 5G KPI dataset based on realistic telecom performance behavior. Real production 5G network KPI data is usually proprietary, so a domain-informed dataset was created for this capstone. The dataset includes RSRP, SINR, throughput, call drop rate, latency, PRB utilization, UE speed, CQI, BLER, HARQ NACK rate, and anomaly label.

### 4. Data Preprocessing and Preparation

The data was checked for missing values and duplicates. Timestamps were converted, outliers were reviewed, engineered features were created, categorical features were encoded, and the data was split into training and test sets using stratified sampling. The final train/test split used 75% training and 25% testing.

### 5. Modeling

The following classification models were evaluated: Logistic Regression, Random Forest, and Gradient Boosting. Random Forest was selected for final tuning because it handles non-linear KPI relationships and provides feature importance.

### 6. Model Evaluation

The models were evaluated using accuracy, precision, recall, F1 score, and ROC-AUC. Recall was selected as the primary metric because missing a degraded network condition can delay troubleshooting and negatively impact users. Cross-validation was used to evaluate model stability, and GridSearchCV was used to tune the Random Forest model.

### Final Recommendation

Machine learning can be used as an early warning layer for 5G network performance monitoring. Network teams should monitor radio quality, retransmission behavior, throughput, BLER, latency, and utilization together rather than relying only on individual thresholds.
