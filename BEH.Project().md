## Signature:
```python
dlab.BEH.Project(data, load_configs, *kwargs)
```

## Description:
A Project class which contains BEH data. Has many public functions in order to organize and manipulate data, as well as plot BEH data. Uses master DataFrames to store calculated dfs from specific functions (e.g. averages stores results of compute_averages as new df under the averages df).

## Parameters for the Project _init_
### Required Arguments:
* **data** (_DataFrame_)

  A DataFrame containing the behavioural data. When using e-prime for testing, you can use the DataFrame created using the import_from_eprime function directly. 

### Optional Arguments:
* **load_configs** (_str_)

  Key for BEH.plot_configs dict used for formatting RT plots. If provided load_configs is not a valid key, an empty dict is loaded in to self.plot_configs. Default = ""

* ****kwargs** (_str_)

  Keyword arguments are used to rename columns where the keyword becames the new name of the column provided as the argument. i.e. PPT = 'Subject' means the column 'Subject' in data will be renamed as 'PPT'.


## Public Methods:
* CompQdata
* compute_avgs
* get_CompQdata
* get_RTdata
* get_conditions
* load_pickle
* plot_CompQAcc
* plot_CompQRT
* plot_configs
* plot_reading_times
* save_pickle

## Public Properties
* ppts
* conditions
* N
 
## Returns:
pandas.DataFrames

## Notes:

## Examples:
```python
import dlab.BEH as BEH
ExperimentName = BEH.Project(data = BEHdata,
                             loadconfigs = "",
                             PPT = "Subject",
                             Condition = 'ConditionTrial',
                             Item = 'ItemID',
                             CompQAcc = "CompQuestion_ACCTrial",
                             CompQRT = 'CompQuestion_RTTrial')
```