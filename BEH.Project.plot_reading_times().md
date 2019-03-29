## Signature:
```python
dlab.BEH.Project.plot_reading_times(self, title, by, config, **kwargs)
```

## Description:
Plotting function that makes a bar graph based on Response Time (RT) by condition. Uses preset config information built by the *plot_configs* function. 

## Parameters:
### Required Arguments:
* **title** (_str_)

  Sets the name of the plot file.

* **by** (_str_, either: _'PPT'_ or _'Item'_ )

  Sets how the averages are done, either by 'PPT', or by 'Item'. 

* **config** (_str_)

  Sets the plotting configs to the dictionary name set in this argument. 

### Optional Arguments:
* ****kwargs** (_list of str_)

  Renames column names pulled from the data. Default = [] 

## Returns:
None

## Notes:


## Examples:
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.plot_reading_times(title = 'Plot 1', by = 'PPT', config = 'QBehQ')
```