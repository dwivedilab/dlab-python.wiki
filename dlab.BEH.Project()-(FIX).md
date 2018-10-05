## Signature:
```python
dlab.BEH.Project()
```

## Description:
A Project class which contains BEH data. Has many public functions in order to organize and manipulate data, as well as plot BEH data. 

## Public Methods:
* summary
* load
* load_pickle
* save_pickle
* compute_diffs
* compute_avgs
* compute_grands
* compute_mean_amps
* plot_EEG
* plot_topomap
* dimensions
* plot_legend
* get_conditions
* ppt

## Public Properties
* ppts
* conditions
* N
  
## Returns:
pandas.DataFrames

## Notes:

## Examples:
```python
import dlab.EEG as EEG
ExperimentName = EEG.Project()
```