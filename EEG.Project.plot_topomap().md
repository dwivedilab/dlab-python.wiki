## Signature:
```python
dlab.EEG.Project.plot_topomap(self, source, conditions, time, vrange = None, fig_title='placeholder_title', show_sensors=False, show_head=True, nlevels=10, contour = True, X = 5, Y = 5)
```

## Description:
Plot a topomap of one or multiple conditions with either contourf or pcolor. 

## Parameters:
### Required Arguments:
* **source** (_pandas.DataFrame_)

  This is a source for the data, this can be any dataframe with conditions as the index, electrodes as columns and a 't' column. It will likely be a self.grands['NAME'] OR self.ppt(PPTID)

&nbsp;
* **conditions** (_str or list_)

  This can be a single string, a one dimensional or two dimensional list of strings. Ex: 'Condition1' OR ['Condition1','Condition2'] OR [['Condition1','Condition2'],['Condition3','Condition4']]

&nbsp;
* **time** (_list, int or float_)

  This should be a list of 2 values [lower, upper], or a single timepoint (int or float)

### Optional Arguments:
* **vrange** (_list or None_), default = None

  If None, uses the min and max values of the data. If list, uses the structure [lower, upper].

&nbsp;
* **fig_title** (_str_), default = 'placeholder_title'

  The name the pdf will be saved as. 

&nbsp;
* **show_sensors** (_bool_), default = False


  If True, dots will be placed on the plot to represent where sensors may be found. 

&nbsp;
* **show_head** (_bool_), default = True

  If True, the head outline will be shown. 

&nbsp;
* **nlevels** (_int_), default = 10

  Number of levels if a contour is used.  If contour style not used, this argument is ignored. 

&nbsp;
* **contour** (_bool_), default = True

  If True, contourf will be used with number levels specified by nlevels. Else, pcolor will be used.

&nbsp;
* **X** (_int or float_), default = 5

  This value times the number of plots on the x axis determines the length of the plot. Tinker with this value and Y if the aspect ratio is off. 

&nbsp;
* **Y** (_int or float_), default = 5

  This value times the number of plots on the y axis determines the height of the plot. Tinker with this value and X if the aspect ratio is off. 

## Returns:
None

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.plot_topomap(source = 'data', conditions = ['Cond1', 'Cond2'], time = [300, 500])
```