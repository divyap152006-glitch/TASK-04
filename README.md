# TASK-04
# Breast Cancer Data Analysis

This project performs basic **Exploratory Data Analysis (EDA)** on a
breast cancer dataset. It loads the dataset, checks for missing values,
displays statistical summaries, visualizes class distribution, and plots
a correlation heatmap of features.

------------------------------------------------------------------------

## 📂 Dataset

-   The dataset is assumed to be in CSV format.\
-   It should contain a column named `diagnosis` with values:
    -   **M** → Malignant (cancerous)
    -   **B** → Benign (non-cancerous)
-   One unused column (`Unnamed: 32`) is dropped if present.

------------------------------------------------------------------------

## 🛠️ Requirements

Make sure you have Python installed along with the following libraries:

``` bash
pip install pandas matplotlib seaborn
```

------------------------------------------------------------------------

## 🚀 How to Run

1.  Place your dataset in the specified location.

2.  Update the file path in the code if needed:

    ``` python
    file_path = r"C:\Users\Divya P\Downloads\data (2).csv"
    ```

3.  Run the Python script.

------------------------------------------------------------------------

## 📊 Code Workflow

### 1. Import Libraries

-   `pandas` → Data handling\
-   `matplotlib & seaborn` → Data visualization

### 2. Load Dataset

``` python
df = pd.read_csv(file_path)
```

### 3. Data Cleaning

-   Drops unnecessary columns.
-   Checks for missing values.

### 4. Basic Information

-   Shape of dataset\
-   Column names\
-   Missing values\
-   Class distribution

### 5. Statistical Summary

-   Generates summary statistics using `df.describe()`.

### 6. Visualizations

-   **Diagnosis Distribution** → Countplot of Benign vs Malignant.\
-   **Correlation Heatmap** → Visualizes feature correlations.

------------------------------------------------------------------------

## 📈 Output Examples

### Diagnosis Distribution

A bar chart showing the number of benign vs malignant cases.

### Correlation Heatmap

A heatmap representing correlation between all numeric features.

------------------------------------------------------------------------

## 📝 Notes

-   Ensure dataset columns match the code expectations.
-   Modify visualizations as needed for deeper analysis.
