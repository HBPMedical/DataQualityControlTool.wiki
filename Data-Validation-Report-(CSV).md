# Data Validation Report (CSV)

The Data Validation report has 2 major report types:

 1) Report with dataset's overall statistics and rows percentages about data completion and validation.
 2) Report for each dateset column with statistics about the values, validation results and suggestions for correcting the invalid data.

If **Data Cleaning** has been performed, then both reports are slightly different from the original ones,  containing additional information about the data cleaning operation.

Here are the templates of those 2 types of reports with explanations for each subsection

## Dataset's Report

### Section with dataset's overall statistics

This QC Report is created on: *Date we run the data validation*

Version of Data Quality Control Tool: *version*

File path: *the file path location of the dataset csv file*

Total number of rows: *integer*,   Total number of columns: *integer*

Is metadata JSON file with table schema provided? *Yes/No*

### Section with data validation and data completeness information
Data Cleaning performed? *Yes/No*

Number of rows with invalid values: *the total number of rows having at least one column with invalid data*

Rows Data Completeness Overall Statistics 
*Table with distribution of number of rows against number of filled columns per row*

Rows Data Validation Overall Statistics
*Table with distribution of number of rows against number of filled -with valid data- columns per row*

## Column's Report
### Table with basic information about the column
|||
|:------------------|---------------------------:|
| Type             | *Text/Integer/Numerical/Nominal/Date* |
|Total number of rows | *column size in rows*|
|Number of rows with data| *how many filled values the column has*|
|Completion percentage| *The % ration of (filled values/column size)*|
|Number of rows with constrain violation| *how many rows contain a value that violates a specified value restriction (like min, max, enum etc) which is described in the dateset schema*|
|Number of rows with datatype violation| *how many rows contain a value that its type differs from the type specified for this particular column in the dataset's schema.*|
|Data Cleansing applied?| *Yes/No*|

### Table with statistics about the column values
The statistics  vary depending on the column datatype. 
#### statistic table for integer datatype
| statistic field | explaination |
|:----------------|-------------:|
|Mode | frequent value in the column|
|Number of occurarrances for the most frequent value (mode) | |
|Minimum value |  |
|Maximum value |  |
|25% of records are below this value(limit value of the first quartile)| Q1 |
| 50% of records are below this value (median)| Q2 |
| 75% of records are below this value (limit value of the third quartile)| Q3 |






