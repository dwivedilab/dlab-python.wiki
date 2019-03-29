## Signature:
```python
dlab.EEG.Project.settings()
```

## Class Description:
A Project class which contains EEG data. Has many public functions in order to organize and manipulate data, as well as plot EEG data. Uses master DataFrames to store calculated dfs from specific functions (e.g. grands stores results of compute_grands as new df under the grands df).

## Data Frames:
### electrode_layouts
Stores pre-created electrode layouts for plotting functions. More can be added to this dataframe for ease of creating a particular layout.
Current Layouts:
* "midlines": [['Fz'],
               ['FCz'],
               ['Cz'],
               ['CPz'],
               ['Pz']]
* "midlines_and_laterals": [['F3','Fz','F4'],
                            ['FC3','FCz','FC4'],
                            ['C3','Cz','C4'],
                            ['CP3','CPz','CP4'],
                            ['P3','Pz','P4']]
* "ROI_medial": [['F3','FC1','Fz','FC2','F4'],
                 ['C3','C1','Cz','C2','C4'],
                 ['P3','PO3','Pz','PO4','P4']]
* "ROI_lateral": [['FT7','F5','F6','FT8'],
                  ['F7','T7','T8','F8'],
                  ['CP5','P7','P8','CP6'],
                  ['PO7','O1','O2','PO8']]

### time_windows
Stores default list of time windows. More lists of time windows can be added if required.
* "default": [(100,300),(300,500),(500,700),(700,900),(900,1100)]

## Notes:
Do not need to call this class, is used within Project() functions to generate plots and analyses.