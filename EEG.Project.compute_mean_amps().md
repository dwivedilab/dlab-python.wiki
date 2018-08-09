## Signature:
```python
dlab.EEG.Project.compute_avgs(self, name, time_windows = 'default')
```

## Description:
Compute grand averages for all participants or for a subset of participants.

## Parameters:
### Required Arguments:
* **name** (_str_)

  The key under which this grands DataFrame will be saved in the dict _self.grands_.

### Optional Arguments:
* **time_windows** (_str, list, or dict_), default = 'default'

  A str key for predefined time_windows in self.settings.time_windows OR a list of time windows (automatically will be named t1, t2, etc) OR a dict with time windows and custom labels.

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.compute_mean_amps(name = 'Mean Amps 20ppts', time_windows = 'default')
```