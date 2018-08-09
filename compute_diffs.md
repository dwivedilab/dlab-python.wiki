## Signature:
```python
dlab.EEG.Project.compute_diffs(self, minuend, subtrahend, difference)
```

## Description:
Compute difference scores between conditions for each ppt and store it back into data: minuend - subtrahend = difference

## Parameters:
### Required Arguments:
* **minuend** (_str_)

  The condition ID for the minuend

&nbsp;
* **subtrahend** (_str_)

  The condition ID for the subtrahend

&nbsp;
* **difference** (_str_)

  The condition id that the difference will be named

### Optional Arguments:
* None

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.compute_diffs(minuend = 'condition2', subtrahend = 'condition1', difference = 'cond2_minus_cond1')
```