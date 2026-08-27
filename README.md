# Task 1: Data Cleaning & Preprocessing

## Internship Task

This project was completed as part of an AI & ML Internship. The objective of this task is to clean and preprocess raw data so that it can be used effectively for machine learning.

## Dataset

The project uses the Titanic dataset (`Titanic-Dataset.csv`), which contains information about Titanic passengers and their survival status.

Some of the features in the dataset include:

- Passenger class
- Passenger age
- Gender
- Number of siblings/spouses
- Number of parents/children
- Fare
- Port of embarkation
- Survival status

## Objective

The main objective of this project is to perform the following data preprocessing steps:

1. Explore the dataset and check basic information.
2. Identify missing values and data types.
3. Handle missing values using appropriate techniques.
4. Convert categorical features into numerical values.
5. Detect and remove outliers.
6. Standardize numerical features.
7. Save the final preprocessed dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colabotary

## Project Workflow

### 1. Data Exploration

The dataset is imported using Pandas and explored using:

- `head()`
- `shape`
- `info()`
- `describe()`
- Missing value checks

This helps in understanding the structure and quality of the dataset.

### 2. Handling Missing Values

The following techniques were used:

- Missing values in `Age` were filled using the median.
- Missing values in `Embarked` were filled using the mode.
- The `Cabin` column was removed because it contained a large number of missing values.

### 3. Removing Unnecessary Columns

The following columns were removed for preprocessing:

- `PassengerId`
- `Name`
- `Ticket`

These columns were not used in the basic machine learning preprocessing workflow.

### 4. Encoding Categorical Variables

Categorical columns were converted into numerical form using one-hot encoding.

The encoded features include:

- `Sex`
- `Embarked`

### 5. Outlier Detection and Removal

Boxplots were used to visualize outliers in numerical features such as:

- Age
- SibSp
- Parch
- Fare

The IQR (Interquartile Range) method was then used to identify and remove outliers.

### 6. Feature Standardization

Numerical features were standardized using Scikit-learn's `StandardScaler`.

After standardization, the numerical features have approximately:

- Mean = 0
- Standard deviation = 1

### 7. Saving the Final Dataset

The cleaned and preprocessed dataset is saved as:

```text
titanic_preprocessed.csv
```

## Project Structure

```text
AI-ML-Internship-Task-1/
│
├── Titanic-Dataset.csv
├── titanic_preprocessed.csv
├── task1_data_preprocessing.ipynb
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Ensure that `train.csv` is in the same directory as the Jupyter Notebook.
4. Open `task1_data_preprocessing.ipynb`.
5. Run all cells from top to bottom.

## Results

The Titanic dataset was successfully cleaned and preprocessed. Missing values were handled, unnecessary columns were removed, categorical variables were encoded, outliers were identified and removed using the IQR method, and numerical features were standardized.

The final dataset is ready for use in machine learning models.

## Author

**Dhairya Shah**

AI & ML Internship - Task 1
