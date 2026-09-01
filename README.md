# Task 1 - Data Cleaning & Preprocessing

This is my submission for **Task 1 of the AI & ML Internship**.

For this task, I worked with the **Titanic dataset** and performed some basic data cleaning and preprocessing steps using Python.

## Dataset

The dataset contains information about passengers on the Titanic, including their age, gender, passenger class, fare, and survival status.

Dataset file:

`Titanic-Dataset.csv`

## What I Did

The following preprocessing steps were performed in the notebook:

* Checked the dataset structure and data types
* Checked for missing values
* Handled missing values in `Age` and `Embarked`
* Removed the `Cabin` column because of the large number of missing values
* Removed columns that were not needed for the preprocessing
* Converted categorical columns into numerical values using one-hot encoding
* Used boxplots to check for outliers
* Removed outliers using the IQR method
* Standardized numerical features using `StandardScaler`
* Saved the cleaned dataset as `titanic_preprocessed.csv`

## Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

The notebook was created and run using **Google Colab**.

## Files

```text
AI-ML-Internship-Task-1/
│
├── Titanic-Dataset.csv
├── titanic_preprocessed.csv
├── task1_data_preprocessing.ipynb
└── README.md
```

## Output

After preprocessing, the cleaned dataset was saved as:

`titanic_preprocessed.csv`

The notebook contains the complete process along with the outputs and visualizations.

## Author

**Dhairya Shah**

AI & ML Internship - Task 1
