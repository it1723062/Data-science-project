# Student Performance Prediction

## Project Overview

This project analyzes student performance and builds regression models to predict the final grade (`G3`). The work follows the main stages of the Data Science lifecycle, from understanding and cleaning the data to exploratory analysis, statistical testing, feature preparation, model comparison, and evaluation.

## Dataset

- **Name:** Student Performance (Portuguese language course)
- **File:** `student-por.csv`
- **Source:** [UCI Machine Learning Repository – Student Performance](https://archive.ics.uci.edu/dataset/320/student)
- **Original dataset citation:** Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Shape used in this project:** 649 rows and 33 columns

The dataset contains student grades and demographic, social, and school-related information from two Portuguese schools. This project uses the Portuguese-language file. The target variable is `G3`, the final grade, on a scale from 0 to 20.

## Project Steps

1. Define the student-performance prediction problem.
2. Load the dataset and inspect its structure and variables.
3. Clean and validate a working copy of the data (`cpydf`).
4. Explore distributions, relationships, and potential outliers.
5. Create visualizations and perform a Welch's t-test.
6. Create two additional features and select model input columns.
7. Split the data into training (70%), validation (15%), and test (15%) sets.
8. Prepare numerical and categorical features using a Scikit-learn `Pipeline` and `ColumnTransformer`.
9. Compare Linear Regression and Random Forest Regression.
10. Evaluate the selected model and discuss limitations and ethical considerations.

## Models and Evaluation

The target `G3` is numerical, so this is a regression task. The project compares:

- **Linear Regression** as the baseline model.
- **Random Forest Regressor** as the second model.

The models are evaluated using MAE, RMSE, and R². Model selection is based on validation performance; the test set is used for the final evaluation of the selected model.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `Student_Project_With_Text.ipynb` in Google Colab or Jupyter Notebook.
4. Run the notebook from the first cell to the last cell.

The notebook reads `student-por.csv` from this repository using the following public raw-file URL:

```text
https://raw.githubusercontent.com/it1723062/Data-science-project/refs/heads/main/student-por.csv
```

Make sure the repository is public and the CSV file remains at that path so the notebook can load it.

## Repository Contents

```text
Data-science-project/
├── Student_Project_With_Text.ipynb
├── student-por.csv
├── README.md
└── requirements.txt
```
