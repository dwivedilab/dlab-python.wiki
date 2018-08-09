## Signature:
```python
dlab.EEG.Project.save_pickle(self, name)
```

## Description:
Saves the active project data as a pickle file in the current working directory. This file can be loaded into Project using load_pickle instead of using load.

## Parameters:
### Required Arguments:
* **name** (_str_)

  Sets the name of the pickle file to be saved (*.p)

### Optional Arguments:
* None

## Returns:
None

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.save_pickle(name = 'MyExperiment 2ppts.p')
```