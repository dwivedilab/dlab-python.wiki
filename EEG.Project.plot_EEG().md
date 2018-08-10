## Signature:
```python
dlab.EEG.Project.plot_EEG(self, source, conditions, electrodes='midlines', colours = None, linestyles = None, fig_title = 'placeholder_title', y_axis_range = None, see_log = True, axis_formatting = True, Y = 13, X = 7)
```

## Description:
Plot ERP waveforms for any number of conditions (optimal viewing at 1-4 conditions) with any colours, line styles and arrangement of electrodes. You must set a y_axis_range or each electrode plot will have its own y_axis_range.

## Parameters:
### Required Arguments:
* **source** (_pandas.DataFrame_)

  This is a source for the data, this can be any dataframe with conditions as the index, electrodes as columns and a 't' column. It will likely be a self.grands['NAME'] OR self.ppt(PPTID)

&nbsp;
* **conditions** (_str_ or _list_)

  This can be a single string or a list of strings. Ex: 'Condition1' OR ['Condition1','Condition2']

### Optional Arguments:
* **electrodes** (_str_ or _list of str_ or _list of list of str_), default = 'midlines'

   String specifying a layout found in self.settings.electrode_layouts OR a 1 or 2 dimensional list of electrodes ex: 'midlines' OR `['Fz','FCz']` OR `[['Fz'],['FCz']], [['Fz','FCz'],['Cz','CPz']]`

&nbsp;
* **colours** (_None or list of str_), default = None

  a list of colours as strings (ex: ['black','red']). The number of colours should match the number of provided conditions or left as None for default colours = ['black', 'red', 'blue', 'purple', ... all others default to black] 

&nbsp;
* **linestyles** (_None or list_), default = None

  A list of linestyles as strings (allowed = ':' for dotted, '-' for solid, '-.' for dash and dot, '--' for dashed) or left as None for default linestyles = all solid

&nbsp;
* **fig_title** (_str_), default = 'placeholder_title'

  The name the pdf will be saved as.

&nbsp;
* **y_axis_range** (_None or list of int_), default = None

  The range of the y-axis as [lower, upper] or if left as None, the range is left as default for each individual plot.

&nbsp;
* **see_log** (_bool_), default = True

  If True, print the log text file. Regardless, the log will be printed as a text file with name fig_title.

## Optional Arguments you shouldn't need to change:
* **axis_formatting** (_bool_), default = True

  If True, apply custom axis formatting. Debugging use only.

&nbsp;
* **Y** and **X** (_int_), default **X** = 7, default **Y** = 13

  Both Y and X can be set to change the aspect ratio.  13 and 7 have been set as defaults respectively through trial and error.

## Returns:
None

## Notes:


## Examples:
```python
import dlab.EEG as EEG
MyExperiment = EEG.Project()
MyExperiment.plot_EEG(source = data, conditions = ['cond1', 'cond2'], electrodes='midlines', colours = None, linestyles = ['-', '-.'], fig_title = 'EEG Plot', y_axis_range = [-3,5],)
```