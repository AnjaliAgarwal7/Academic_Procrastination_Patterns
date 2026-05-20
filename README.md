Academic Procrastination Analysis using Machine Learning

A data-driven behavioural analysis framework for studying academic procrastination among university students using statistical analysis, PCA, XGBoost, and Explainable AI (SHAP).

Overview: -
Academic procrastination is a common behavioural issue affecting student productivity, academic performance, emotional well-being, and self-regulation.
This project analyses procrastination behaviour as a continuous behavioural phenomenon instead of treating it as a fixed categorical condition.

The framework combines:
* Behavioural Analysis
* Statistical Validation
* Machine Learning
* Explainable AI
To identify dominant behavioural factors influencing procrastination among students.

Objectives: -
* Analyse academic procrastination behaviour among students
* Construct a Procrastination Index to measure behavioural intensity
* Identify behavioural patterns using Principal Component Analysis (PCA)
* Classify procrastination levels using XGBoost
* Improve interpretability using SHAP analysis
* Compare behavioural variability between survey and interview datasets

Datasets: -
Survey Dataset
* 501 student responses
* Collected using Google Forms
* Includes behavioural, emotional, academic, and digital distraction features

Interview Dataset
* 50 student responses
* Used for behavioural validation and consistency analysis

Behavioural Features: -
The project analyses features related to:
* Task Delay
* Emotional Stress
* Self-Regulation
* Digital Distraction
* Study Habits
* Academic Confidence
* Anxiety and Burnout
* Social Media Usage
* AI Tool Usage


Methodology: -

1. Data Collection
Survey and interview responses collected from university students.

2. Data Preprocessing
* Missing value handling
* Data cleaning
* Feature normalization
* Conversion of Likert-scale responses into numerical values
* Removal of inconsistent responses

3. Feature Engineering
Behavioural variables grouped into:
* Task Delay
* Emotional Stress
* Self-Regulation
* Digital Distraction

4. Procrastination Index Construction
A behavioural index was constructed to measure procrastination intensity.
* Phase 1: Initial behavioural aggregation
* Phase 2: Refined behavioural representation

5. Statistical Validation
Kolmogorov–Smirnov (KS) Test used to validate refinement of the Procrastination Index.

6. PCA Analysis
Principal Component Analysis used for:
* Dimensionality reduction
* Behavioural pattern extraction
* Redundancy removal

7. Machine Learning Classification
XGBoost classifier used to categorize students into:
* Low
* Medium
* High procrastination levels

8. Explainable AI: -
SHAP analysis used to identify important behavioural contributors influencing predictions.

Technologies Used: -
* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* SHAP
* Matplotlib
* Seaborn

Result: -
Survey Dataset
* Accuracy: 93%
* F1-score: 0.93

Interview Dataset
* Accuracy: 100%
* Strong behavioural consistency observed

Key Findings: -
* Procrastination behaves as a continuous behavioural spectrum
* Emotional stress and self-regulation were major influencing factors
* PCA successfully reduced dimensional complexity
* SHAP improved interpretability of behavioural predictions

Statistical Analysis: -
KS Test: -
* KS Statistic = 0.443
* p-value < 0.001

Validated significant improvement between:
* Phase 1 Index
* Phase 2 Refined Index

PCA Observations: -

Survey Dataset
* PC1 explained approximately 50.3% variance

Interview Dataset
* PC1 explained approximately 94.6% variance

Project Structure: -
```bash
academic-procrastination-analysis/
│
├── datasets/
├── notebooks/
├── preprocessing/
├── models/
├── outputs/
├── visualizations/
├── README.md
```
How to Run: -
1. Install required libraries:

```bash
pip install pandas numpy scikit-learn xgboost shap matplotlib seaborn
```

2. Open Jupyter Notebook:

```bash
jupyter notebook
```

3. Run the notebook files step-by-step.

Outputs Generated: -
* KS Test ECDF Plot
* PCA Explained Variance Plot
* Confusion Matrix
* Classification Reports
* SHAP Feature Importance Graphs
* Correlation Heatmaps
* Behavioural Distribution Graphs

My Contribution: -
* Data preprocessing and behavioural analysis
* PCA implementation and interpretation
* Machine learning model development using XGBoost
* SHAP-based explainable AI analysis
* Statistical validation using KS Test
* Visualization and behavioural insight generation

Future Scope: -
* Larger behavioural datasets
* Real-time procrastination monitoring
* Educational intervention systems
* Deep learning integration
* Student behavioural analytics platforms

Publication Status: -
Research paper submission to Springer Journal is currently in progress.

Authors: -
Anjali Agarwal
Sahana B P

License: -
This project is developed for academic and research purposes only.
