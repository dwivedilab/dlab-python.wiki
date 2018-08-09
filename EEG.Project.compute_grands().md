## Signature:
```python
dlab.EEG.Project.compute_avgs(self, name, ppts = [])
```

## Description:
Compute grand averages for all participants or for a subset of participants

## Parameters:
### Required Arguments:
* **name** (_str_)

  The key under which this grands DataFrame will be saved in the dict _self.grands_.

### Optional Arguments:
* **ppts** (_list of int_), default = [ ]

  The ppts that will be included in these grands. By default includes all ppts.

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.compute_grands(name = 'Grands 5 ppts', ppts = [1,2,3,4,5])
```