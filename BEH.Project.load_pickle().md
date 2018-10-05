## Signature:
```python
dlab.BEH.Project.load_pickle(self, path)
```

## Description:
If the Project has been generated and saved before, the pickle file can be loaded using this function returning a Project object. Loading from the pickle is faster than loading from the EMSE files each time.

## Parameters:
### Required Arguments:
* **name** (_str_)

  A string referring to the file being loaded if the pickle (.p) file is in the same directory as the Notebook (which is the default save location). If not then this requires a full file path. 

### Optional Arguments:
* None

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.load_pickle(name = 'MyExperiment 2ppts.p')
```