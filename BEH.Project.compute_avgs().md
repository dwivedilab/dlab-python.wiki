## Signature:
```python
dlab.BEH.Project.compute_avgs(self, inputs, outputs, groupby=[])
```

## Description:
Compute an average of certain conditions for each participant

## Parameters:
### Required Arguments:
* **inputs** (_list of str_)

  A list of conditions that are in the data to be average for each ppt

&nbsp;
* **outputs** (_list of str_)

  Condition names for the output averages

### Optional Arguments:
* **groupby** (_list of str_)

  Data column names to organize output means by

## Returns:
pandas.DataFrame

## Notes:


## Examples (FIX):
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.compute_avgs(inputs = ['cond1', 'cond2', 'cond3'], output = 'Average of cond123')
```