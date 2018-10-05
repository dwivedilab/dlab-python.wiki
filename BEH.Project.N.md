## Description
This property represents the number of unique participants loaded in the Project

## Getter
Returns the number of participants loaded in _self.data_

## Setter
None

## Example
```python
>>> import dlab.BEH as BEH
>>> MyExperiment = EEG.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.N
3
```