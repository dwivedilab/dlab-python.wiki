### Signiture:
dlab.io.export_to_excel(filename, dfs, output_sheet_names)

### Description:
Exports the supplied dfs to separate sheets in a single excel file.  This should be run at the end of a notebook.

### Parameters:
Required Arguments:
* filename (str) -- file name of exported excel file. Must end with '.xlsx'
* dfs (list of pandas.DataFrame) -- pandas.DataFrame(s) to be exported to Excel provided as a [list]. To write multiple sheets in one Excel File, provide each DataFrame in the [list]. 
* output_sheet_names (list of str) -- Name of the sheet in the exported Excel file. For each DataFrame provided in 'dfs', a sheet name must also be supplied as a [list].

### Returns:
Pandas DataFrame

### Notes:


### Examples:
`
import dlab.io  
io.export_to_excel(filename = Data  
                   dfs = [df_EEG, df_Beh, df_extradata)  
                   output_sheet_names = [EEG Data, Behavioural Data, Extra Data]  
                   )
`