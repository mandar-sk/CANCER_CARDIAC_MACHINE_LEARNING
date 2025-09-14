# Machine Learning for Early Detection of Cardiac Dysfunction in Cancer Patients

This repository contains the code and analysis for the research paper: **"Echocardiographic Machine-Learning-Enabled Phenotyping for Early Identification of Cardiac Dysfunction in Newly Diagnosed Cancer Patients: A Cardio-Oncology Study."**

The project develops an interpretable machine learning framework to detect early signs of cardiac dysfunction in newly diagnosed cancer patients using routine echocardiographic parameters. The Gradient Boosting Machine (GBM) model built here achieves outstanding performance in distinguishing cancer patients from healthy controls, highlighting the potential for AI-driven tools in cardio-oncology.

## Project Objectives

### Primary Objective
* To build and validate a machine learning model that accurately classifies newly diagnosed cancer patients and healthy controls using echocardiographic data.

### Secondary Objectives
* To perform detailed statistical comparisons of 17 echocardiographic parameters between the cancer and control groups.
* To conduct a sensitivity analysis by removing patients with known comorbidities (hypertension, diabetes, etc.) to validate the robustness of the findings.

## Methodology

The project follows a two-pronged approach: a rigorous statistical analysis followed by predictive machine learning modeling.

### 1. Dataset
* **Source:** A retrospective observational study of data from a multispeciality hospital.
* **Cohorts:** The dataset includes 1,100 anonymized patient records, divided into two groups:
    * **Cancer Group:** 500 newly diagnosed cancer patients.
    * **Control Group:** 600 clinically healthy individuals.
* **Features:** The analysis is based on 17 key echocardiographic parameters measuring left and right heart function and dimensions.

### 2. Statistical Analysis
* **Assumption Testing:** Data was tested for normality (Shapiro-Wilk test) and homogeneity of variance (Levene's test).
* **Hypothesis Testing:** Due to non-normal data distribution, the **Mann-Whitney U test** was used to compare the groups.
* **Effect Size:** **Cliff's δ**, a non-parametric measure, was calculated to quantify the magnitude of the differences between the groups.

### 3. Machine Learning Workflow
* **Data Splitting:** The data was split into an 80% training set and a 20% validation set using stratified sampling.
* **Model Benchmarking:** Ten different classification algorithms (including Logistic Regression, KNN, Random Forest, and Gradient Boosting) were benchmarked using 10-fold cross-validation.
* **Model Selection:** The **Gradient Boosting Machine (GBM)** was selected as the final model due to its perfect ROC-AUC score (1.000) and zero variance in cross-validation.
* **Evaluation:** The final GBM model was evaluated on the hold-out validation set using Accuracy, Precision, Recall, F1-Score, a Confusion Matrix, and the ROC curve.

## Key Results

The analysis confirmed that significant subclinical cardiac dysfunction is present in newly diagnosed cancer patients, even before they begin therapy.

### Statistical Findings
* Statistically significant differences were found in **15 out of 17** echocardiographic parameters between the cancer and control groups.
* Parameters like **LVGLS, RVGLS, DTI, and RV2D FAC** showed large effect sizes, indicating substantial differences in cardiac function, particularly in myocardial strain.

*[Insert Figure 1: Effect Sizes (Cliff's δ) for Echocardiographic Parameters (Complete Dataset)]*

### Machine Learning Performance
* The final GBM model achieved near-perfect classification performance on the unseen validation data:
    * **Accuracy:** 99.5%
    * **ROC-AUC:** 1.000
    * **Misclassification:** Only one cancer patient was misclassified as control, with zero false positives.

*[Insert Figure 2: Confusion Matrix for Cancer vs Control Classification]*

### Feature Importance
* Model interpretation revealed that **Left Ventricular Global Longitudinal Strain (LVGLS)** was the single most important predictor of cancer status.
* LVEF and RVGLS were also highly influential, confirming that both left and right ventricular systolic function are critical in distinguishing the two groups.

*[Insert Figure 3: Top 10 Most Important Echocardiographic Features (GBM)]*


### Prerequisites
* Python 3.8+
* Jupyter Notebook or any Python IDE