## Description
This property represents the list of unique conditions loaded in the Project

## Getter
Returns the list of all conditions loaded in _self.data_

## Setter
Sets the conditions to be used from EEG.data

## Example
```python
>>> import dlab.EEG as EEG
>>> MyExperiment = EEG.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.conditions
['cond1','cond2','cond3']
```

```python
>>> import dlab.EEG as EEG
>>> MyExperiment = EEG.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.conditions = ['cond1','cond3']
['cond1','cond3']
```
