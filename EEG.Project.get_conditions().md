## Signature:
```python
dlab.EEG.Project.get_conditions(self, condition_id)
```

## Description:
Retrieve a subset of conditions (single or multiple) from _self.data_.

## Parameters:
### Required Arguments:
* **condition_id** (_str or list_)

  A condition ID or a list of condition IDs that are in _self.data_

### Optional Arguments:
* None

## Returns:
List

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.get_conditions(condition_id = 'Condition1')
```