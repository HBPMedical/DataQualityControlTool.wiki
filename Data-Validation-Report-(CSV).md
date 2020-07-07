# Data Validation Report (CSV)

The Data Validation report has 2 major report types:

 1) Report with dataset's overall statistics and rows percentages about data completion and validation.
 2) Report for each dateset column with statistics about the values, validation results and suggestions for correcting the invalid data.

If **Data Cleaning** has been performed, then both reports are slightly different from the originals containing information about the 

Here are the templates of those 2 types of reports with explanations for each subsection
## Dataset's Report

### Section with dataset's overall statistics

This QC Report is created on *Date we run the data validtation*

Version of Data Quality Control Tool: *version*

File path: *the file path location of the dataset csv file*

Total number of rows: *integer*,   Total number of columns: *integer*

Is metadata JSON file with table schema provided? *Yes/No*

Data Cleaning performed? *Yes/No*

Number of rows with invalid values: *the total number of rows having at least one column with invalid data*