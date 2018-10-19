## Signature:
```python
dlab.io.import_from_eprime(raw_dir, formatted_dir, merged_output_name="", encoding = "UTF-16")
```

## Description:
Imports data from all behavioural Eprime Excel formatted data files (.txt) in a specific directory. The data is then merged into one file (.txt) that can be imported into Project.data.

## Parameters:
### Required Arguments:
* **raw_dir** (_str_)

  File path of the folder with the Eprime (.txt) files to be imported as pandas.DataFrame.  

* **formatted_dir** (_str_)

  File path of the folder to put the formatted files output the formatted .

* **merged_output_name** (_str_)

  Name of the output merged file (.txt).

### Optional Arguments:
* **encoding** (_str_)

  Encoding to use when python opens the Eprime files (.txt). Default encoding for Eprime 2.0 is UTF-16. Default = 'UTF-16'

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.io as io  
import os  
io.import_from_eprime(raw_dir = os.path.join(os.getcwd(), "Data", "Behavioural Data", "Raw PPT Files"),  
                      formatted_dir = os.path.join(os.getcwd(), "Data", "Behavioural Data", "Formatted PPT Files"
                      merged_output_name = "My Beahvioural Data"
                     )
```