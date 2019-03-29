## Signature:
```python
dlab.EEG.Project()
```

## Description:
A Project class which contains EEG data. Has many public functions in order to organize and manipulate data, as well as plot EEG data. Uses master DataFrames to store calculated dfs from specific functions (e.g. grands stores results of compute_grands as new df under the grands df).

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