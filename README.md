# SecOps-Sentinel-Machine-Learning-Threat-Detection-Packet-Telemetry

This project demonstrates how to build an end-to-end security analytics and anomaly detection pipeline using Python and scikit-learn. Structured around the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) framework, it processes network session logs, cleans telemetry data, performs feature engineering, and uses machine learning to detect brute-force intrusions while predicting network packet sizes.



### Goal

Develop a machine learning pipeline (`main.ipynb`) that ingests network session logs (`odd_students.csv`), cleans and engineers threat indicators, and trains supervised models to:
1. Classify session activities into **Benign** vs. **BruteForce** attack categories.
2. Forecast **Average Packet Size** (`avg_packet_size`) based on session parameters and security metrics.



### What I Built

* **Exploratory Data Analysis (EDA)**: Analyzed dataset distributions, missing value patterns, and correlation matrices across 6,000 network session entries.
* **Data Preprocessing & Cleaning**: Imputed missing transport protocol data with `'UNKNOWN'`, standardized mixed casing (`tcp` to `TCP`), and applied median imputation to continuous metrics (`bytes_received`, `signal_strength`).
* **Feature Engineering**: Created a custom `login_failure_rate` metric to isolate credential spraying and brute-force behaviors.
* **Categorical Encoding**: Converted target security labels into numeric indices and applied dummy encoding (`pd.get_dummies`) to multi-class variables.
* **Threat Classification Pipeline**: Built a Decision Tree baseline and trained a Random Forest Classifier evaluated via 5-fold cross-validation and confusion matrices.
* **Telemetry Regression Model**: Constructed a Linear Regression model to forecast average packet size payloads.
* **Feature Importance Analysis**: Extracted and visualized the top 10 predictors driving automated threat detection.



###  Tools & Libraries

* **Python 3**
* **Pandas** (Data Manipulation & Cleaning)
* **NumPy** (Numerical Analysis)
* **Matplotlib & Seaborn** (Data Visualization & Correlation Heatmaps)
* **Scikit-Learn** (Preprocessing, Feature Encoding, Decision Trees, Random Forest, Linear Regression, Cross-Validation)


### isualizations & Screenshots

1. **Feature Correlation Matrix**  
   ![Feature Correlation Matrix](screenshots/Feature_Correlation_1.JPG)

2. **Attack Category Distribution in Network Traffic**  
   ![Attack Category Distribution](screenshots/Attack_Categories_NetworkTraffic.JPG)

3. **Confusion Matrix: Predicted vs. Actual Attacks**  
   ![Confusion Matrix](screenshots/Confusion_Matrix_Predicted_VS_ActualAttacks.JPG)

4. **Top 10 Features Driving Threat Detection**  
   ![Feature Importances](screenshots/10Feature_Driving_Attack_Detection.JPG)



### How It Works

1. **Log Data Ingestion & Imputation**  
   Raw log sessions are ingested from `odd_students.csv`. Missing data points in continuous columns (`bytes_received`, `signal_strength`) are filled using column medians, and missing categorical protocols are assigned an `'UNKNOWN'` label.

2. **Feature Engineering & Threat Metrics**  
   A custom ratio metric isolates authentication risk:

                               failure_logins
            login_failure = ----------------------
                               login_attempts + 1

   This captures brute-force patterns directly before feeding features to the model.

3. **Model Training & Cross-Validation**  
   Features are split into 80% training and 20% testing sets. 
    The **Random Forest Classifier** achieves strong classification accuracy, validated across 5 distinct folds (`cross_val_score`).
    The **Linear Regression** model estimates continuous payload sizes (`avg_packet_size`) evaluated by $R^2$ and MAE metrics.

4. **Threat Insight & Performance Evaluation**  
   Model performance is summarized using a Classification Report (Precision, Recall, F1-Score) and a Seaborn Confusion Matrix to minimize false negatives in security detection.



### What I Learned

* Structuring security data science workflows around the **CRISP-DM** process.
* Handling real-world data issues such as missing values, casing inconsistencies, and class imbalance.
* Engineering security domain-specific metrics from raw authentication logs.
* Training and evaluating supervised machine learning models (Ensembles vs. Baselines) using cross-validation.
* Interpreting model feature importances to identify key indicators of network compromises.


### Why This Project Matters

This project demonstrates:

**Cybersecurity Analytics**: Applying machine learning directly to network security telemetry.
**Applied Machine Learning**: Practical implementation of classification, regression, feature engineering, and cross-validation.
**Data Science Workflow**: Converting noisy, raw log data into actionable security intelligence.
**Security Operations Focus**: Aligning data model metrics with threat detection goals.
