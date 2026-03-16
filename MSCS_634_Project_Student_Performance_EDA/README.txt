# Student Performance Data Mining – Exploratory Data Analysis

## Overview

This project performs exploratory data analysis (EDA) on the **Student Performance Dataset** from the UCI Machine Learning Repository. The goal is to understand the relationships between academic, demographic, and behavioral variables that may influence student performance.

The analysis focuses on:

- Data inspection
- Data cleaning
- Exploratory data analysis
- Visualization of relationships between variables

This project is part of the **MSCS 634 Data Mining course**.

---

## Dataset

Source: UCI Machine Learning Repository  
Dataset: Student Performance Dataset

The dataset contains information about Portuguese secondary school students and includes demographic, social, and academic attributes.

Key variables include:

| Variable | Description |
|--------|-------------|
| G1 | First period grade |
| G2 | Second period grade |
| G3 | Final grade |
| studytime | Weekly study time |
| failures | Number of past class failures |
| absences | Number of school absences |

Dataset size:

- **649 observations**
- **33 variables**

---

## Data Cleaning

The following preprocessing steps were performed:

- Verified that the dataset contains **no missing values**
- Checked for **duplicate records**
- Examined potential **outliers using boxplots**
- Verified variable data types

The dataset was well structured and required minimal cleaning.

---

## Exploratory Data Analysis

Several visualizations were created to explore patterns in the data:

- Distribution of final grades (histogram)
- Boxplots of numerical variables
- Pairplot analysis of academic variables
- Correlation heatmap

These visualizations help identify relationships between academic performance and other student characteristics.

---

## Key Insights

The exploratory analysis revealed several important findings:

- **Strong correlations exist between G1, G2, and G3 grades**
- **Past academic failures negatively correlate with final performance**
- **Study time shows a moderate positive relationship with grades**
- Behavioral factors show weaker correlations with academic outcomes

These insights provide a foundation for predictive modeling in future stages of the project.

---

## Project Structure

MSCS_634_Project
│
├── data
│ ├── student-por.csv
│ ├── student-mat.csv
│ └── student.txt
│
├── notebooks
│ └── student_performance_EDA.ipynb
│
├── images
│
├── README.md
│
└── requirements.txt


---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Author

**Nasser Hasan Padilla**  
Master of Science in Computer Science  
University of the Cumberlands

