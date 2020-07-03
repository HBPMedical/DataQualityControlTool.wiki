# GUI User Guide

The tool has a tab for each data type (tabular, DICOM) and usage of the GUI is a straightforward procedure.

## Tabular Tab

![tabular tab](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/img/gui_csv_screenshot.png)

The user loads the dataset csv file first and selects which column that contains the primary key of each row (this information is necessary for the tool to produce statistics about row completion).

We need to have a json file containing the table schema (metadata) of the dataset csv file. This json must follows the [frictionless data table-schema specifications](https://specs.frictionlessdata.io/table-schema/).
