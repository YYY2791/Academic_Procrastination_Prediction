# Predicting Academic Procrastination among Students Using Machine Learning

## 1. Project Overview

This project investigates the use of machine learning to predict academic procrastination among students. Assignment delay frequency is used as a proxy indicator of academic procrastination. The study examines the relationship between students' digital behaviour, study habits and assignment delay frequency.

## 2. Dataset

The Student Digital Distraction Dataset contains 500 student records and 23 attributes. A total of 19 predictors are included in the model development process.

The target variable is `Assignment_Delay_Frequency`, which consists of three categories.

| Category | Number of Records | Percentage |
|----------|------------------:|-----------:|
| Rarely | 53 | 10.6% |
| Sometimes | 297 | 59.4% |
| Often | 150 | 30.0% |
| Total | 500 | 100.0% |

## 3. Development Environment
| Software / Library | Version |
|--------------------|---------|
| Python | 3.14.3 |
| pandas | 3.1.2 |
| NumPy | 2.5.5 |
| Matplotlib | 3.11.2 |
| Scikit-learn | 1.10.0 |
| Joblib | 1.6.0 |

The implementation uses a Jupyter Notebook within PyCharm.

## 4. Methodology
The implementation consists of the following stages.

1. Data loading and quality assessment
2. Exploratory data analysis
3. Target definition and data leakage prevention
4. Stratified train-test split (80:20)
5. Feature ranking using mutual information
6. Numerical standardisation and one-hot encoding
7. Stratified five-fold cross-validation
8. Hyperparameter tuning using GridSearchCV
9. Model evaluation and comparison
10. Model storage and verification

## 5. Classification Models

Four machine learning classifiers are evaluated alongside a baseline classifier.

- Logistic Regression (LR)
- Decision Tree (DT)
- Random Forest (RF)
- Support Vector Machine (SVM)
- Dummy Classifier (Baseline)

Macro F1 is the primary evaluation metric because it gives equal weight to each class regardless of its frequency.

## 6. Experimental Results
The following results are obtained from the independent test set of 100 records.

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|-------|---------:|----------------:|-------------:|---------:|
| Baseline | 0.5900 | 0.1967 | 0.3333 | 0.2474 |
| LR | 0.6800 | 0.6092 | 0.5811 | 0.5925 |
| DT | 0.7100 | 0.6464 | 0.5295 | 0.5370 |
| RF | 0.6900 | 0.4689 | 0.4772 | 0.4630 |
| SVM | 0.5800 | 0.5204 | 0.5219 | 0.5180 |

Logistic Regression achieves the highest macro F1 score of 0.5925 using all 19 predictors. Decision Tree achieves the highest accuracy of 71%.

### Model Performance Comparison

![Model Performance](Capstone_2/Capstone_Results/Figures/03_Model_Performance.png)

### Confusion Matrices

![Confusion Matrices](Capstone_2/Capstone_Results/Figures/04_Confusion_Matrices.png)

## 7. Repository Structure

| File / Directory | Description |
|------------------|-------------|
| Capstone_II.ipynb | Complete machine learning implementation |
| student_digital_distraction.csv | Original dataset |
| Saved_Models/ | Five trained classification models |
| Result_Tables/ | Nine experimental results tables |
| Figures/ | Four visualisations |
| Experiment_Configuration.json | Software versions and experimental settings |
| Capstone_Results.zip | Archive of experimental outputs |

All project files are stored in the `Capstone_2` directory.

## 8. Running the Project

1. Download and extract the repository.
2. Open the Capstone_2 directory in PyCharm.
3. Configure the Python environment with the required libraries.
4. Open Capstone_II.ipynb.
5. Ensure that the dataset is located in the same directory as the notebook.
6. Restart the notebook kernel to clear previous execution states.
7. Select Run All to execute all notebook cells sequentially.
The experimental outputs are generated in the Capstone_Results directory. Running the export cells replaces the existing local result files.

The software versions and experimental settings are recorded in Experiment_Configuration.json.

## 9. Model Verification

All five saved models are reloaded and evaluated using the same 100 test records. The predictions before and after reloading are identical for all five models.

## 10. Limitations and Future Work

The limited sample size and uneven class distribution affect the generalisability of the findings. The evaluation focuses on recorded assignment delay categories.

Future research could incorporate larger datasets, longitudinal behavioural data and actual assignment submission records to evaluate predictions of future assignment delays.
