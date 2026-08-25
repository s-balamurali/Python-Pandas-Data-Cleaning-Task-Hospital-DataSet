# Python Data Cleaning Practice Task

A hands-on **data cleaning practice task** completed in Jupyter Notebook using **Python and Pandas** on a hospital dataset.

## Objective

To practice common data cleaning techniques and convert a raw dataset into a cleaner, analysis-ready dataset.

## Main Data Cleaning Steps

- Checked the dataset structure, data types, missing values, and duplicates.
- Removed duplicate records.
- Cleaned and standardized text fields such as patient names, gender, city, state, department, doctor names, visit type, and appointment status.
- Handled missing values in selected columns.
- Converted `Age`, `Wait_Time_Minutes`, and `Consultation_Fee` into appropriate numeric formats.
- Converted `Appointment_Date` and `Appointment_Time` into appropriate date/time formats.
- Removed invalid appointment-date records after date conversion.
- Exported the cleaned dataset as a CSV file.

## Tools Used

- Python
- Pandas
- Jupyter Notebook

## Files

- `Python Data Cleaning Project.ipynb` — Jupyter Notebook containing the data cleaning steps.
- `hospital_data.csv` — Raw dataset.
- `hospital_data_cleaned.csv` — Cleaned dataset.

## Key Learning

This task helped me practice practical Pandas techniques such as:

`drop_duplicates()` · `fillna()` · `str.replace()` · `pd.to_numeric()` · `pd.to_datetime()` · `astype()`

This was completed as a **practice exercise to strengthen Python and data-cleaning skills**.
