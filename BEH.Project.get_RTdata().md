## Signature:
```python
dlab.BEH.Project.get_RTdata(critical_conditions = [], summarize = True, remove_extremes = [200,5000], identify_missing_data = True, filter_outliers = 2)
```

## Description:
Pulls the RT data from the Project.data Dataframe, removes extreme response times between specified window, finds missing data, and removes outliers by specified number of St. Devs.

## Parameters:
### Required Arguments:
* **critical_conditions** (_list of str_)

  A list of critical conditions to be summarized and pulled from Project.data

### Optional Arguments:
* **summarize** (_bool_)

  If true, outputs a data summary. Default = True

* **remove_extremes** (_list of int_)

  Removes extreme trials that are not between the specified range. Default = [200,5000]

* **identify_missing_data ** (_bool_)

  Identifies if there is any missing data points in Project.data. Default = True

* **filter_outliers** (_int_)

  Removes trials if RT for the trial is above or below 2 St. Deviations of a given ppt's average RT. Default = 2

## Returns:
pandas.DataFrame

## Notes:
columns: {'PPT':'Subject', 'WordPos':'Trial', 'Condition':'condition', 'List':'ExperimentName', 'Item':'item', 'RT':'ShowText.RT'}

## Examples (FIX):
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.get_RTdata(critical_conditions = ['cond1','cond2'])
```