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
required_columns = ['PPT', 'Condition', 'Item','CompQAcc', 'CompQRT']

## Returns:
pandas.DataFrame

## Notes:
None

## Examples (FIX):
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.get_CompQdata()
```