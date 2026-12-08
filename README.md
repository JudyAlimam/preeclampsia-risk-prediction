# Early Prediction of Preeclampsia Using Multi-Source Maternal Health Data

Machine learning project for early preeclampsia risk prediction using three independent maternal-health datasets and robustness testing under realistic data challenges.

🎤 **Presented at the 23rd Learning and Technology International Conference (Effat University, 2026)**

> **Random Forest: 84.7% accuracy · 0.848 F1 · 0.951 AUC.** 8 models, 3 datasets, stress-tested under class imbalance, label noise and feature drift.

📄 [Research paper](docs/preeclampsia_ml_report.pdf) · 🖼️ [Conference poster](docs/conference_poster.png) · 📊 [Presentation](docs/preeclampsia_presentation.pdf) · 📓 [Notebook](notebooks/preeclampsia_ml_analysis.ipynb)

This project led to my senior capstone, [BADIRA](https://github.com/JudyAlimam/Badira-AI), which adapts the modelling to each dataset's profile.

## Project Overview

This project evaluates machine learning models for early preeclampsia prediction across three maternal-health datasets. The study compares model performance under standard and adversarial conditions, including class imbalance, label noise, and feature distribution drift.

Eight supervised machine learning models were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine
- K-Nearest Neighbors
- Naive Bayes
- Gradient Boosting
- XGBoost

## Key Results

- **Random Forest** achieved the strongest overall performance on Dataset 1:
  - **84.7% test accuracy**
  - **0.848 F1-score**
  - **0.951 AUC**

- Label noise caused the largest performance degradation across models.

- SMOTE improved performance when minority maternal-risk classes were underrepresented.

- A soft-voting ensemble of Random Forest, Naive Bayes, and Gradient Boosting achieved a **0.735 validation F1-score** under feature distribution drift.

- No single optimization technique improved every dataset, highlighting the importance of robustness testing before clinical deployment.

## Results & Visualizations

### Dataset 1 — Feature Importance
Random Forest identified blood sugar and systolic blood pressure as the most influential predictors.

![Dataset 1 Feature Importance](results/dataset1_feature_importance.png)

### Dataset 1 — Model Performance
Random Forest achieved the strongest overall performance, with approximately 84.7% accuracy and a 0.951 AUC-ROC.

![Dataset 1 Model Performance](results/dataset1_model_performance.png)

### Dataset 2 — Label Noise Experiment
Model performance under the introduced label-noise condition.

![Dataset 2 Label Noise Results](results/dataset2_label_noise_results.png)

### Dataset 3 — Ensemble Model
The soft-voting ensemble achieved approximately 73.3% accuracy and a 0.735 F1-score.

![Dataset 3 Ensemble Results](results/dataset3_ensemble_results.png)

## Methodology

The project follows a complete machine learning workflow:

1. Exploratory Data Analysis
2. Data Cleaning and Preprocessing
3. Feature Scaling and Encoding
4. Baseline Model Training
5. 5-Fold Stratified Cross-Validation
6. Adversarial Robustness Testing
7. Hyperparameter Tuning with GridSearchCV
8. Feature Selection
9. Class Balancing with SMOTE
10. Soft-Voting Ensemble Evaluation

## Adversarial Conditions

Three realistic data challenges were tested:

- **Dataset 1:** Class imbalance addressed using SMOTE
- **Dataset 2:** 5% label noise introduced to simulate annotation errors
- **Dataset 3:** Gaussian noise applied to systolic blood pressure to simulate feature distribution drift

## Technologies

Python · scikit-learn · XGBoost · Pandas · NumPy · Matplotlib · Seaborn · imbalanced-learn · Jupyter Notebook

## Repository Structure

- `data/` — Maternal health datasets
- `docs/` — Research paper and conference poster
- `notebooks/` — Complete machine learning analysis notebook
- `results/` — Model results and visualizations
- `requirements.txt` — Python dependencies

## My Contribution

This project was completed as a three-person team.

My contribution included leading:

- Exploratory Data Analysis
- Feature-importance interpretation
- Model improvement for Dataset 3
- Collaborative interpretation of results, figures, report writing, and presentation development

## Documentation

The `docs/` folder contains:

- Full project research paper
- Conference poster
- Project presentation

## Authors

- Judy Al Imam
- Dana Al Mounayer
- Sedra Al Jundi

## Course

**CS4082 — Machine Learning**  
Effat University

## Disclaimer

This project was developed for academic and research purposes. The results are based on publicly available datasets and should not be interpreted as a clinical diagnostic tool.
