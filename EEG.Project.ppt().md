## Signature:
```python
dlab.EEG.Project.ppt(self, ppt_id)
```

## Description:
Retrieve data for a single ppt.

## Parameters:
### Required Arguments:
* **ppt_id** (_int_)

  An int ppt id in _self.data_

### Optional Arguments:
* None

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.ppt(ppt_id = 1)
```