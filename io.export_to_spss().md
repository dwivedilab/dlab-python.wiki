## Signature:
```python
dlab.io.export_to_spss(filename, df, reset_index = False, DataType = 0, measure = 'scale', column_width = 8, align = 'right')
```

## Description:
Exports and saves the supplied pandas.DataFrame to a single SPSS data file (.sav).  This should be run at the end of a notebook.

## Parameters:
### Required Arguments:
* **filename** (_str_)

  File name of exported excel file. Must end with '.sav'  

  &nbsp;  
* **df** (_pandas.DataFrame_)

  pandas.DataFrame to be loaded into SPSS
  
&nbsp;  

### Optional Arguments:
* **reset_index** (_bool_), default = False

  Resets the index and adds it to the SPSS data file as a column. Useful in PPT is an index.
  
&nbsp;
* **DataType** (_int_), default = 0 (Numerical Data)

  Type of data (defined in Variable view of SPSS)

&nbsp;
* **measure** (_str_), default = 'scale'

  Sets measure of data (defined in Variable view of SPSS)

&nbsp;
* **column_width** (_int_), default = 8

  Sets width of data column (defined in Variable view of SPSS)

&nbsp;
* **align** (_str_), default = 'right'

  Sets cell alignment for data column (defined in Variable view of SPSS)

## Returns:
None

## Notes:


## Examples:
```python
import dlab.io as io  
io.export_to_SPSS(filename = 'SPSS Data',  
                   df = df_EEG,  
                   reset_index = True  
                   )
```