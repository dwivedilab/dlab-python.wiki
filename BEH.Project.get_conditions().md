## Signature:
```python
dlab.BEH.Project.get_conditions(conditions)
```

## Description:
Pulls the list of conditions that is stored in Project.data

## Parameters:
### Required Arguments:
* **critical_conditions** (_list of str_)

  A list of critical conditions to be summarized and pulled from Project.data

### Optional Arguments:
None

## Returns:
pandas.DataFrame

## Notes:


## Examples (FIX):
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.get_conditions()
```