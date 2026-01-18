\# Multimodal Diabetes Prediction



\## 1. Project Overview

This project implements a multimodal machine learning framework for diabetes prediction by integrating heterogeneous data sources. The objective is to study how combining structured clinical data, sensor-based lifestyle features, and unstructured medical text can improve robustness and early detection compared to unimodal models.



The project follows a systematic pipeline starting from unimodal baselines to early and late multimodal fusion strategies.



---



\## 2. Data Sources



\### 2.1 Clinical Data

\- Source: Kaggle / UCI Machine Learning Repository (PIMA Indians Diabetes Dataset)

\- Description: Structured tabular data containing medical measurements such as glucose level, BMI, blood pressure, insulin, age, and outcome label.



\### 2.2 Sensor Data

\- Source: Engineered lifestyle features inspired by publicly available wearable datasets (UCI HAR, PhysioNet)

\- Description: Simulated sensor signals representing daily activity and physiological patterns, including average heart rate, step count, sleep duration, and activity level.



\### 2.3 Medical Text Data (NLP)

\- Source: Kaggle Medical Transcriptions Dataset (`mtsamples.csv`)

\- Description: De-identified clinical transcription notes used as unstructured medical text for NLP-based feature extraction.



Note: Due to privacy and availability constraints, datasets from different sources were aligned for experimental multimodal modeling, which is a common practice in academic healthcare research.



---



\## 3. Methodology



\### 3.1 Preprocessing

\- Clinical data: Missing value handling using median imputation, followed by feature scaling.

\- Sensor data: Removal of invalid values and standardization.

\- Text data: Cleaning, normalization, and TF-IDF vectorization.



\### 3.2 Modeling Strategy

The following models were implemented:

1\. Clinical-only baseline model

2\. Sensor-only baseline model

3\. NLP-only baseline model

4\. Early fusion model (feature-level fusion)

5\. Late fusion model (prediction-level fusion)

6\. Full multimodal model (clinical + sensor + NLP)



Logistic Regression was used as the baseline classifier to ensure interpretability and fair comparison across modalities.



---



\## 4. Evaluation Metrics

Model performance was evaluated using:

\- Accuracy

\- Precision

\- Recall

\- F1-score

\- ROC-AUC



Special emphasis was placed on recall and ROC-AUC due to their importance in healthcare applications.



---



\## 5. Key Findings

\- Clinical data provided a strong predictive baseline.

\- Sensor and NLP modalities showed limited standalone performance but contained complementary signals.

\- Early fusion improved class separability as reflected by ROC-AUC.

\- Late fusion improved prediction confidence and accuracy.

\- The full multimodal model demonstrated improved robustness compared to unimodal approaches.



---



\## 6. Project Structure



