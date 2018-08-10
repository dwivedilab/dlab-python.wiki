## Signature:
```python
dlab.EEG.Project.plot_legend(self, y_axis_range, filename, axis_formatting = True)
```

## Description:
Create a legend in the Plots folder with specified y_axis_range

## Parameters:
### Required Arguments:
* **y_axis_range** (_list of int_)

  A list specified as [lower, upper] that sets how upper and lower y-axis bounds 

&nbsp;
* **filename** (_str_)

  The filename of the legend

### Optional Arguments you should not need to change:
* **axis_formatting ** (_bool_), default = True

  If True, apply custom axis formatting. Debugging use only.

## Returns:
None

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.plot_legend(y_axis_range = [-5, 10], filename = 'MyLegend')
```