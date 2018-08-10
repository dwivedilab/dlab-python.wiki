## Description
This property represents the number of unique participants loaded in the Project

## Getter
Returns the number of participants loaded in _self.data_

## Setter
None Implemented Currently

## Example
```python
>>> import dlab.EEG as EEG
>>> MyExperiment = EEG.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.N
3
```
