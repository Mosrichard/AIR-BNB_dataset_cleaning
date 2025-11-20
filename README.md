🏡 Airbnb Data Cleaning Project

This project demonstrates a complete end-to-end data cleaning workflow applied to an Airbnb dataset using Python and Pandas.
The goal is to transform raw data into a clean, structured, and machine-learning-friendly dataset.

📁 Project Overview

Raw datasets often contain inconsistent formatting, missing values, duplicates, and unnecessary columns.
This project performs systematic cleaning steps to improve the dataset quality and usability.

🧹 Data Cleaning Steps

Below is the exact workflow I followed:

✅ 1. Load the Dataset

Imported the CSV file using pandas.

Viewed column names and structure using:

.head()

.info()

.columns

✅ 2. Group Columns

Identified:

Columns to use

Columns to drop

Unnecessary or irrelevant columns were removed.

✅ 3. Standardize Column Names

Converted all column names to lowercase for consistency.

Replaced spaces with underscores for easier coding.

✅ 4. Check for Duplicates

Verified duplicates using:

df.duplicated().sum()


Removed all duplicated rows.

✅ 5. Handle Missing Values (NaN)

Counted missing values per column.

Dropped rows with critical NaN values.

Cleaned and merged updated data back into the main DataFrame.

Verified again to ensure no remaining NaN values.

✅ 6. Format Host Verification Columns

Converted host_identified_verified values to UPPERCASE for readability.

Converted True/False values to 1 and 0 for ML-friendly encoding.

✅ 7. Reset Index

After deleting duplicates, reset the index using:



✅ 8. Clean Price-Related Columns

Performed formatting on money-related columns:

Removed dollar symbols ($)

Removed commas (, )

Removed spaces

Converted them to int type for numerical analysis



✅ 9. Export Cleaned Dataset

Saved the cleaned DataFrame to a new CSV file:

df.to_csv("airbnb_cleaned.csv", index=False)

📊 Final Output

A fully cleaned dataset that is:

Consistent

Duplicate-free

Numeric columns properly formatted

Fully ready for EDA or Machine Learning

🛠 Technologies Used

Python

Pandas

Jupyter Notebook / VS Code

📦 Dataset

Airbnb dataset containing information such as:

host details

listing characteristics

reviews

prices

location metrics
(Dataset not included due to licensing — add your own file in the project folder)

📘 How to Use

Clone the repository

Place the raw dataset file inside the project folder

Run the Jupyter Notebook or Python script to clean the data

Use the exported airbnb_cleaned.csv for further analysis
