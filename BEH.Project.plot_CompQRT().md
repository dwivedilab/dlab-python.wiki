## Signature:
```python
dlab.BEH.Project.plot_CompQRT(self, title, by, conds = [], ppts = [], items = [], c = 'blue', y_axis_range = None, X = 5, Y = 5, capsize = 10, x_tick_rotation = False)
```

## Description:
Plotting function that makes a bar graph based on Response Time (RT) by condition. Can set the name of the outputted file, or set it to do a by participant or a by items analysis. Plots can be customized with optional arguments. 

## Parameters:
### Required Arguments:
* **title** (_str_)

  Sets the name of the plot file.

* **by** (_str_, either: _'PPT'_ or _'Item'_ )

  Sets how the averages are done, either by 'PPT', or by 'Item'. 

### Optional Arguments:
* **conds** (_list of str_)

  List of specific conditions to plot, default plots all conditions. Default = [] 

* **ppts** (_list of int_)

  List of specific participants to plot, default plots all participants. Default = []

* **items** (_list of str_)

  List of specific items to plot, default plots all items. Default = []

* **y_axis_range** (_list of int_)

  Sets the lower and upper bounds for the y axis. The default automatically sets a y-axis range. Default = None

* **c** (_str_)

  Sets the colour of the bars in the bar graph. Accepts many native Matplotlib colours. Default = 'blue' 

* **X** (_int_)

  Set the size of the plot by the x-axis. Default = 5

* **Y** (_int_)

  Sets the size of the plot by the y-axis. Default = 5

* **capsize** (_int_)

  Sets the size of the Confidence Interval caps. Default = 10

* **x_tick_rotation** (_bool_)

  Sets if the x-axis labels are straight or rotated (useful if condition names are long). Default = False

## Returns:
None

## Notes:


## Examples:
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.plot_CompQRT(title = 'Plot 1', by = 'Item')
```