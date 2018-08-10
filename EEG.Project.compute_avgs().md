## Signature:
```python
dlab.EEG.Project.compute_avgs(self, inputs, output)
```

## Description:
Compute an average of certain conditions for each participant

## Parameters:
### Required Arguments:
* **inputs** (_list of str_)

  A list of conditions that are in the data to be average for each ppt

&nbsp;
* **output** (_str_)

  A condition name for the output average

### Optional Arguments:
* None

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.compute_avgs(inputs = ['cond1', 'cond2', 'cond3'], output = 'Average of cond123')
```