# GUI User Guide

The tool has a tab for each data type (tabular, DICOM) and the usage of the GUI is a straightforward procedure.

## Tabular Tab

![tabular tab](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/img/gui_csv_screenshot.png)

### Data Validation
The user loads the dataset csv file first and selects the column that contains the primary key of each row (this information is necessary for the tool to produce statistics about row completion).

If we need to validate the data, we need to have a json file containing the table schema (metadata) of the dataset csv file. This json must follows a modified [frictionless data table-schema specifications](https://specs.frictionlessdata.io/table-schema/). The modified schema of that json file can be found [here](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/mip-table-schema.json). In short, it is a simple modification that adds **MIPType** property in the **field** json object. The acceptable values for this property are `text`, `numerical`, `integer`, `nominal` and `date`, depending on the original **field** object **type** property value.

If we don't have a metadata file, we can create a new one by selecting the **Infer schema** checkbox. After that, we give the number of rows that the tool will based on for the schema inference. Also, we declare the maximum number of categories that a `nominal` MIPType variable can have. 

By clicking on **Save Schema** button, we could save the metadata json. Then, we can edit the file by using any text editor, and make any corrections needed. For example, correcting the **MIPType** or removing/adding categories for `nominal` MIPType variables. 

Alternatively, we could skip saving the json metadata file and just produce a report, although the data validation will be based on the uncorrected inferred schema. Both, inferred schema file and the pdf report, will be saved in the given  **output folder**, by clicking **Create Report** button. The names of the output files will be:
* `<dataset>`_report.pdf
* `<dataset>`.json

### Data Cleaning
After reviewing the **Data Validation** pdf report created in the previous step (Please refer to the **Data Validation Report** wiki section for further details), we can proceed with the data cleaning operation. We repeat the previous steps (we don't use the infer schema option in any case) and select the **Perform Data Cleaning** check button. **Caution!** The original dataset csv file will be replaced by the "cleaned" one!

##
~[image dicom GUI](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/img/gui_dicom_screenshot.png)