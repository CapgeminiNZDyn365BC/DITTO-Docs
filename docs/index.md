# Data Import & Transformation Tool (DITTO)

The Data Import and Transformation Tool (DITTO) streamlines the importing process of transactional data and allows the user to save the mappings for reuse.

It is available on the following pages within Business Central:

* General Journal, Recurring General Journal, Intercompany Journal, Payment Journal
* Sales Journal, Purchase Journal
* Fixed Asset journal, Fixed Asset G/L Journal, Fixed Asset Reclassification journal
* Job Journal, Job G/L Journal
* Item Journal

You can also use DITTO to transform your data as you import it rather than manipulating in excel and it is also possible to import data to other tables in Business Central not just into journals.

Click on the topic below to access the help:

* [Import from excel](index.md#import-from-excel)
* [Import Data using a data exchange definition](index.md#import-data-using-a-data-exchange-definition) (e.g. for an xml file)
* [Transform Data](index.md#transform-data)
* [Import to other tables](index.md#import-to-other-tables)

# Setup

A permission set (IIIIMP IMPORT) is included with the app.  Assign this to users who will be using the

# Import from Excel

## Process

A Mapping Code is required for each type of excel template you want to import.  A Mapping code needs to be setup only once, and then can be reused. To import a file follow the process below.

1. On any of the supported pages, select Process / Import from Excelto launch the import prompt.

2. Type in a new Mapping Codeor select an existing one. 

3. Upon importing the file, ensure that the Edit Mapping Before Validate field is set to true if you are setting up a new code or want to change an existing one. This allows users to edit the mapping before importing the lines.

![](images/project-import-from-excel/import-from-excel-2022-06-14-2.png)

4. Select Next.  On the following screen you may specify what row the header data begins.

![](images/project-import-from-excel/import-from-excel-2022-06-14-6.png)

5. Select Next. Mappings will be suggested based on the column headings in your import file compared to the field names in Business Central.

![](images/project-import-from-excel/import-from-excel-2022-06-14-9.png)

Those that are not recognised must be matched manually. To do this, drill down (using the ...) on an incorrectly matched Field Name or one that is empty and select the appropriate field that links to the one in your excel file.

![](images/project-import-from-excel/import-from-excel-2022-06-14-8.png)

!!! info
    All dimensions are available to map to and are shown at the bottom of the lookup list.

6. Click Next and Save Mapping (you will be prompted to save if the mappings you have added are different from the Mapping code you selected) to move to the Preview page:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-23.png)

This will show the data that will be imported to the journal. You can modify the data here before choosing Finish.

Any errors will be shown in Red, and you can see the details by clicking on the error indicator text *1 Error* :

![](images/project-import-from-excel/import-from-excel-2022-06-14-11.png)

or, to see all errors select Manage /Show Errors. All the errors will be shown with details of the Row, Column, Value and error message details.

![](images/project-import-from-excel/import-from-excel-2022-06-14-12.png)

You can correct the data in the Preview or close the tool, correct in the excel spreadsheet and reimport.

7. When all data is valid choose Apply Data to save the data to the journal.

![](images/project-import-from-excel/import-from-excel-2022-06-14-13.png)

!!! info
    If you do not correct all data and choose finish you will be prompted if you want to discard the errors and import the remaining data.

# Import data using a data exchange definition

Allows import from other kinds of files using a data exchange definition.  The data exchange can be setup to use Xml, Variable Text, Fixed Text or Json.

In the example below we are creating a data exchange definition for importing a payroll xml file into a general journal.

1. Create a new data exchange definition

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-21-1.png)

2. Set the file type as xml, and the Reading/Writing codeunit as 1203 (Import XML file to data Exch.)

!!! info
    If you are not using Xml you need to change the Reading/Writing codeunit . e.g. for Fixed text use 1241

3. Set the Line type to Default

4. Import the file structure (Manage > Import File Structure then select xml file to import

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-21-2.png)

5. Remove */root* and */root/row* lines, and renumber the columns from 1 so there are no gaps.

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-9.png)

Now we need to add this data exchange definition to our mapping code for importing to a general journal.

6. Go the General Journal and run the Import from excel wizard and create a new mapping code:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-10.png)

7. Use the new mapping code on the import and select the xml file you want to import:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-11.png)

8. Select Next to preview the data:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-12.png)

9. Select Next to correct the suggested field names (if required):

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-14.png)

10. Save the mapping code, preview, then Apply the Data to create the journal lines.

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-15.png)

# Transform Data

!!! warning
    The use of this tool should be restricted to users that understand the implications of the changes they are making to data.

Use a Transformation rule to correct data on the fly rather than manipulating in excel first.

In the example below we are correcting the Department dimension code values as we import the file, transforming the old value to the new value.

1. Create a new Transformation rule

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-21-9.png)

2. Select the Custom Transformation Type, and add the Map From-To Values:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-21-10.png)

3. Continue with your import - now the data does not show as in error on the Preview page, and when you apply the data the new values are inserted on the GL line.

!!! info
    The transformation rules you create can be used by any mapping code
    A good use of this is for transforming G/L Account or dimension value when you are migrating your data to Business Central.

# Import to other tables

!!! warning
    The use of this tool should be restricted to users that understand the implications of the changes they are making to data.

It is now possible for you to import data into any table.

This is done using the new Import Transform Tasks that you can access from the menu as well as from the Import wizard on the journal.

1. Create a new code and complete the highlighted fields below (the rest will be updated once you have imported you file):

|  |  |
| --- | --- |
| **Column Name** | **Description** |
| Code | Unique code for your Import/Transform Task |
| Table ID | The Table ID of the table you want to import the data to |
| Table Name | The table Name |
| Description | A description for you Import/Transform Task |
| Start Row | The row at which to start import (usually 2 if you have a single header line) |
| Data has Headers | Yes if there are header fields in the file |
| Data Exchange Definition | If you are using a data exchange definition use the lookup to select the correct one. |
| Mapped Fields | This will show the number of mapped fields for the task |
| Two Step Import | Allows close and save of data part way through the import process.  These will be saved to Saved Import Headers. |
| Allow Modify | Allows you to modify existing data in the BC tables so should be used with caution.  If not ticked all data will be treated as an insert, if data already exists with the same primary key you would get an error. |
| Get Data from Table | Allows you to get data from an existing table rather than importing. e.g. update an existing G/L account field |

In the example below data will be imported into the Job Planning lines table.

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-1.png)

2. Once the details have been set on this page for the table you want to import to, select Run Import/Transform to add the mappings for the line fields. 

3. Set the Edit Mapping before Validate to On,  select the import file then Next:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-2.png)

4. Adjust the suggested field mappings if required, then choose Next to save.

5. You can save the data (if you selected that option on the Import/Transform Task) to continue later , or select Apply Data : 

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-8.png)

The records will be inserted into the table.

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-3.png)

6. If you selected to Close and Save your data (to finish and apply later) you would get a message :

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-4.png)

You can find your saved data by clicking on the Saved Imports link on Import/Transform Tasks page:

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-23-2.png)

 Or search for Saved Import Headers 

![](images/project-import-from-excel/data-import-transformation-tool-2022-06-22-7.png)

Select Edit Values and/or Run Import to continue with your data load.

If you have any issues with DITTO don't hesitate to [contact](mailto:businesscentraladmin@capgemini.com) us.