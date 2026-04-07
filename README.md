# 🧪 Student Social Media Analysis: Data Preprocessing

This repository focuses on the **Data Preprocessing** phase of the Student Social Media Addiction dataset. The goal is to prepare the raw data for machine learning models by handling categorical variables and implementing a robust strategy for missing values.

## 🎯 Project Objectives
*   **Categorical Encoding:** Convert text-based features into numerical formats using One-Hot Encoding.
*   **Data Integrity Check:** Audit the dataset for missing values and calculate their impact.
*   **Advanced Imputation:** Apply specific statistical strategies (Mean, Median, Mode, or KNN) based on the nature and volume of missing data.

## 🛠️ Tech Stack
*   **Python**: Core programming language.
*   **Pandas & NumPy**: For data manipulation and structural analysis.
*   **Scikit-Learn**: 
    *   `OneHotEncoder`: To transform categorical features.
    *   `SimpleImputer`: For statistical imputation (Mean/Median/Mode).
    *   `KNNImputer`: For sophisticated, neighbor-based data recovery.

## ⚙️ Preprocessing Workflow

### 1. One-Hot Encoding
To handle non-numeric data like **Gender**, the project uses `OneHotEncoder`. 
*   **Transformation:** The original `Gender` column is split into `Gender_Female` and `Gender_Male`.
*   **Reintegration:** These new binary columns are inserted back into the exact position of the original column to maintain data structure.

### 2. Missing Value Analysis
The script performs a three-tier audit:
*   Total percentage of missing values across the entire dataset.
*   Column-specific missing value ratios.
*   Ranking columns with the highest missing data to prioritize cleaning.

### 3. Dynamic Imputation Strategy
The project follows a logic-based plan to fill missing data:
| Data Type | Missing % | Strategy Applied |
| :--- | :--- | :--- |
| **Numeric** | < 5% | **Mean Imputation** |
| **Numeric** | 5% - 15% | **Median Imputation** |
| **Numeric** | > 15% | **KNN Imputer** (n=5) |
| **Categorical** | Any | **Mode Imputation** (Most Frequent) |

## 📊 Results
*   **Original Shape:** (705, 13)
*   **Processed Shape:** (705, 14) (Increase due to One-Hot Encoding)
*   **Final Status:** 0 missing values remaining. The dataset is fully cleaned and ready for modeling.

## 📂 File Structure
*   `Students Social Media Addiction.csv`: The source dataset.
*   `Preprocessing_Task.ipynb`: The Jupyter notebook containing the encoding and imputation logic.
*   `README.md`: Documentation of the preprocessing steps.

---
*Developed as part of a Data Science workflow for academic data analysis.*
