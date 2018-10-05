## Signature:
```python
dlab.BEH.Project.CompQdata
```

## Description:
Two-dimensional size-mutable, potentially heterogeneous tabular data structure with labeled axes (rows and columns). Arithmetic operations align on both row and column labels. Can be thought of as a dict-like container for Series objects. The primary pandas data structure.

## Parameters:
### Required Arguments:
* None

### Optional Arguments:
* **data** (_numpy ndarray (structured or homogeneous), dict, or DataFrame_)

  Dict can contain Series, arrays, constants, or list-like objects
  versionchanged :: 0.23.0
    If data is a dict, argument order is maintained for Python 3.6 and later.

* **index** (_Index or array-like_)

  Index to use for resulting frame. Will default to RangeIndex if no indexing information part of input data and no index provided.

* **columns** (_Index or array-like_)

  Column labels to use for resulting frame. Will default to RangeIndex (0, 1, 2, ..., n) if no column labels are provided

* **dtype** (_dtype, default None_)

  Data type to force. Only a single dtype is allowed. If None, infer

* **copy** (_boolean, default False_)

  Copy data from inputs. Only affects DataFrame / 2d ndarray input

## Returns:
pandas.DataFrame

## Notes:


## Examples:
```python
import dlab.BEH as BEH
MyExperiment = BEH.Project()
MyExperiment.CompQdata
```