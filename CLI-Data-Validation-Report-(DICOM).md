# Data Validation Report (DICOM)
The report has 3 major sections:
 1. Section with general information about the tool and execution parameters.   
 2. Section with General and Validation Statistics
 3. Section with of MRI protocols

Here is the template of the MRI Sequences Report along with some comments and explanations. 

## Section with general information

This Report is created on: * Date the report is created*
Version of Data Quality Control Tool: *Version of the tool*
Main folder path where DICOM files are stored: *folder path of the Dicom Root Folder*
Total subfolders scanned: *number of subfolders that the tool has scanned and read the including dcm files, note there is an assumption of one subfolder per patient*

## Section with General and Validation Statistics 

Total number of patients with valid MRI sequences: 
Total number of valid MRI sequences: 
Total number of invalid MRI sequences: 
Total number of invalid DICOM (.dcm) files: 

## Section with of MRI protocols
Here, all the distinct MRI protocols (of all valid and invalid Sequences) are listed in a table. Those protocols are retrieved from the `SeriesDescription` Dicom tag. 