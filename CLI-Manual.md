# Data Validation Report (CSV)

terminal command and options:

``` shell
Usage: qctool csv <options> <csv file> <schema json>

  This command produces a validation report for <csv file>.

  The report file is stored in the same folder where <csv file> is located.

  <schema json> file MUST be compliant with frirctionless   data table-
  schema specs(https://specs.frictionlessdata.io/table-schema/) or   with
  Data Catalogue json format.

Options:
  --clean                 Flag for performing data cleaning.The cleaned file will 
                          be saved in the report folder.

  -m, --metadata [dc|qc]  Select "dc" for Data Catalogue spec json
                          or "qc" for frictionless spec json.

  -r, --report [xls|pdf]  Select the report file format.
  -o, --outlier FLOAT     outlier threshold in standard deviations.
  --help                  Show this message and exit.
  ```

**outlier threshold** input field is related with the outlier detection for numerical variables of the incoming dataset. The way that the Data Quality Control tool handles the outlier detection of a certain numerical variable, is that first calculates the **mean** and the **standard deviation** based on the valid values of that column and then calculates the upper and the lower limit by the formula: `upper_limit = mean + outlier threshold * standard deviation`, `lower_limit = mean - outlier threshold * standard deviation`. If any value is outside those limits then it is considered as an outlier. 

The report file will be saved in the folder where the incoming dataset file is located.

## General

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
#### Statistic table for Integer Datatype
| statistic field | explanation |
|:----------------|-------------:|
|Mode | *most frequent value in the column* |
|Number of occurrences for the most frequent value (mode) | |
|Minimum value |  |
|Maximum value |  |
|25% of records are below this value(limit value of the first quartile)| *the middle number between the smallest number and the median of the  set of values* |
| 50% of records are below this value (median)| *the median of the set of values / 50% of the data lies below this point* |
| 75% of records are below this value (limit value of the third quartile)| *the middle value between the median and the highest value of the set of values* |

#### Statistic table for Numerical Datatype
| statistic field | explanation |
|:----------------|-------------:|
| Mean | *the expected value or average* |
| Standard deviation | *measure of the amount of variation of a set of values* |
| Minimum value |  |
| Maximum value |  |
|25% of records are below this value(limit value of the first quartile)| *the middle number between the smallest number and the median of the  set of values* |
| 50% of records are below this value (median)| *the median of the set of values / 50% of the data lies below this point* |
| 75% of records are below this value (limit value of the third quartile)| *the middle value between the median and the highest value of the set of values* |
| Outlier upper bound | *mean + 3 * standard deviation* |
| Outlier lower bound | *mean - 3 * standard deviation* |
| Total number of outliers (outside 3 std.dev) | |
| Rows with outliers | *list of [row number, value]*|

#### Statistic table for Date Datatype
| statistic field | explanation |
|:----------------|-------------:|
|Mode | *most frequent value in the column* |
|Number of occurrences for the most frequent value (mode) | |
|Minimum value |  |
|Maximum value |  |

#### Statistic table for Text Datatype
| statistic field | explanation |
|:----------------|-------------:|
| Count of unique values (for text variables) | |
| Most frequent value | *most frequent value in the column* |
| Number of occurrences for most frequent value | |
| 5 most frequent values |  |
| 5 least frequent values |  |

#### Statistic table for Nominal Datatype
| statistic field | explanation |
|:----------------|-------------:|
| Most frequent value | *most frequent value in the column* |
| Number of occurrences for most frequent value | |
| List of category values |  |
| Number of categories |  |

### Suggested corrections for datatype violations
If there are datatype violations and the tool succeeds to find corrections for some of them, then the suggested corrections are presented in a table with the following structure.

| invalid value | proposed correction |
|---------------|---------------------|


### Suggested corrections for constraint violations
If there are constraint violations and the tool succeeds to find corrections for some of them, then the suggested corrections are presented in a table with the following structure.

| invalid value | proposed correction |
|---------------|---------------------|

### Values that will be replaced with null

The invalid values that the tool has not been able to propose any corrections,  will be replaced with *null*. Those invalid values are presented in this section in a list. 