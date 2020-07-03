# GUI User Guide

The tool has a tab for each data type (tabular, DICOM) and the usage of the GUI is a straightforward procedure.

## Tabular Tab

![tabular tab](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/img/gui_csv_screenshot.png)

The user loads the dataset csv file first and selects the column that contains the primary key of each row (this information is necessary for the tool to produce statistics about row completion).

We need to have a json file containing the table schema (metadata) of the dataset csv file. This json must follows a modified [frictionless data table-schema specifications](https://specs.frictionlessdata.io/table-schema/). The modified schema of that json file can be found [here](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/mip-table-schema.json). In short, it is a simple modification that adds **MIPType** property in the **field** json object. The acceptable values for this property are `text`, `numerical`, `integer`, `nominal` and `date`, depending on the original **field** object **type** property value.
