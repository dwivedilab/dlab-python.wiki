## Signature:
```python
dlab.EEG.Project.dimensions(self, _input)
```

## Description:
Used to calculate the dimensions of electrodes in plot_EEG and conditions in plot_topomap. Is left as a public function in the event the user wants to test out a list before using in a function. Tests the layout of the plot (the number of rows and coloumns).

## Parameters:
### Required Arguments:
* **_input** (_str, list of str or list of list of str_)

  The input electrodes for plot_EEG or input conditions for plot_topomap

### Optional Arguments:
* None

## Returns:
x (_int_), y (_int_)

## Notes:

