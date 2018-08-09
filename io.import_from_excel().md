## Signature:
```python
dlab.io.import_from_excel(filename, sheetname)
```

## Description:
Imports data from an Excel FIle (.xlsx) into a pandas.DataFrame called 'xl'. 

## Parameters:
### Required Arguments:
* **filename** (_str_)

  File path of .xlsx file to be imported as pandas.DataFrame.  

  &nbsp;  
* **sheetname** (_str_)

  Name of the worksheet in the .xlsx file to be imported as pandas.DataFrame.
  
## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.io as io  
import os  
io.import_from_excel(filename = os.path.join(os.getcwd(), "my_excel_file.xlsx"),  
                     sheetname = "my_sheet"
                     )
```