# Elevate Labs AI & ML Internship — Task 2  
## Data Cleaning & Missing Value Handling (House Prices Dataset)

This repository contains my work for Task 2 of the Elevate Labs AI & ML Internship.

The goal of this task is to clean a real-world dataset by:
- Identifying missing values
- Visualizing missing data
- Dropping columns with extremely high missing values
- Filling numerical missing values using median
- Filling categorical missing values using mode
- Validating the dataset after cleaning



##  Files in this Repository

- `Task2_data_cleaning (2).ipynb` → Notebook containing all cleaning steps  
- `train.csv` → Original dataset  
- `train_cleaned.csv` → Cleaned dataset after preprocessing  



##  What Was Done

1. Loaded the House Prices dataset using Pandas.
2. Identified missing values using `.isnull().sum()`.
3. Visualized missing values using a bar chart.
4. Dropped columns with more than 80% missing values.
5. Filled missing values in:
   - Numerical columns using **median**
   - Categorical columns using **mode**
6. Validated that the final dataset has **zero missing values**.
7. Saved the cleaned dataset as a new CSV file.



##  How to Run

1. Download the notebook and both CSV files.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Upload `train.csv` in the same environment.
4. Run the cells step by step.



##  Conclusion

This task demonstrates the importance of data cleaning and missing value handling before applying any machine learning model. The final dataset is now clean and ready for further analysis or modeling.
