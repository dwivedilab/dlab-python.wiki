## Signature:
```python
dlab.io.export_to_excel(filename, dfs, output_sheet_names)
```

## Description:
Exports and saves the supplied pandas.DataFrame(s) to separate sheets in a single excel file (.xlsx).  This should be run at the end of a notebook.

## Parameters:
### Required Arguments:
* **filename** (_str_)

  File name of the exported excel file. Must end with '.xlsx'  

  &nbsp;  
* **dfs** (_list of pandas.DataFrame_)

  pandas.DataFrame(s) to be exported to Excel provided as a [list]. To write multiple sheets in one Excel File, provide each DataFrame in the [list]. 

  &nbsp;  
* **output_sheet_names** (_list of str_)

  Name of the sheet in the exported Excel file. For each DataFrame provided in 'dfs', a sheet name must also be supplied as a [list].

## Returns:
None

## Notes:


## Examples:
```python
import dlab.io as io  
io.export_to_excel(filename = 'Data',  
                   dfs = [df_EEG, df_Beh, df_extradata),  
                   output_sheet_names = ['EEG Data', 'Behavioural Data', 'Extra Data']  
                   )
```