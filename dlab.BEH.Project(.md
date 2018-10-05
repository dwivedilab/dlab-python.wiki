## Signature:
```python
dlab.BEH.Project()
```

## Description:
A Project class which contains BEH data. Has many public functions in order to organize and manipulate data, as well as plot BEH data. 

## Public Methods:
* CompQdata
* RTdata
* compute_avgs
* data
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
ExperimentName = BEH.Project()
```