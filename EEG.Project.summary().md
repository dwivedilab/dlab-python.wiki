## Signature:
```python
dlab.EEG.Project.summary(self, sections = ['Time', 'Electrode', 'Plotting', 'Data', 'Grands', 'Mean Amps'])
```

## Description:
Prints a summary of the Project, or a subset section of the summary.

## Parameters:
### Required Arguments:
* None

### Optional Arguments:
* **sections** (_str_), default = ['Time', 'Electrode', 'Plotting', 'Data', 'Grands', 'Mean Amps']

  Set this if you want to see a subset of the summary print out of Project (i.e. set to an array of the sections headers). Leave as default to see complete summary. 

## Returns:
_str_

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.summary(sections = ['Data', 'Grands'])
```