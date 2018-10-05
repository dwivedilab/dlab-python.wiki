## Description
This property represents the list of unique conditions loaded in the Project

## Getter
Returns the list of all conditions loaded in _self.data_

## Setter
Sets the conditions to be used from BEH.data

## Example
```python
>>> import dlab.BEH as BEH
>>> MyExperiment = BEH.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.conditions
['cond1','cond2','cond3']
```

```python
>>> import dlab.BEH as BEH
>>> MyExperiment = EEG.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.conditions = ['cond1','cond3']
['cond1','cond3']
```
