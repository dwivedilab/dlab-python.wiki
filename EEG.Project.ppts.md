## Description
This property represents the list of unique participants loaded in the Project

## Getter
Returns the list of all participants loaded in _self.data_

## Setter
None Implemented Currently

## Example
```python
>>> import dlab.EEG as EEG
>>> MyExperiment = EEG.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.ppts
[1,2,3]
```
