## Description
This property represents the list of unique participants loaded in the Project

## Getter
Returns the list of all participants loaded in _self.data_

## Setter
Sets the participants to be used from BEH.data

## Getter Example
```python
>>> import dlab.BEH as BEH
>>> MyExperiment = BEH.Project()
>>> MyExperiment.load(r"mypath")
>>> MyExperiment.ppts
[1,2,3]
```

## Setter Example
```python
>>> import dlab.BEH as BEH
>>> MyExperiment = BEH.Project()
>>> MyExperiment.ppts = [1,3] #Inelig ppts: 2
>>> MyExperiment.ppts
[1,3]
```