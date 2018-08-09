## Signature:
```python
dlab.EEG.Project.load(self, path)
```

## Description:
The load function allows all bin files in an EMSE workspace to be loaded into self.data. Note that this function uses the loaded settings.t and settings.electrodes to label the imported data.  The file name is used to define the PPT # and the Condition ID. For this to work, the ppt ID must follow the last underscore in the project name.

## Parameters:
### Required Arguments:
* **path** (_str_)

  Provide a path to where the bins are saved as a string. Ex: r'FULLPATHHERE'

### Optional Arguments:
* None

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.load(path = r'C:\\Users\...\MyExperiment\EMSE\Original')
```