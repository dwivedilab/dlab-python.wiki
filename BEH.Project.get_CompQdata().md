## Signature:
```python
dlab.BEH.Project.get_CompQdata(self)
```

## Description:
Pulls CompQdata from Project.data Dataframe

## Parameters:
### Required Arguments:
None

### Optional Arguments:
None

## Returns:
pandas.DataFrame

## Notes:
required_columns = ['PPT', 'Condition', 'Item','CompQAcc', 'CompQRT']

## Examples (FIX):
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.get_CompQdata()
```