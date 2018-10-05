## Summary
This module uses an object-oriented approach to organizing EEG data in pandas DataFrames. BEH.py contain two class objects in which all functions and data management are stored. 

## Classes
* Project

  The Project class stores and organizes pandas.DataFrames related to BEH data. This is the class that will be used to initialize a Notebook and store the data. 

&nbsp;
* settings

  The settings class stores default information used in BEH analysis (e.g. Comprehension Question Accuracy, Response times, etc.). The information created by this class can be edited/tailored after initialization for a specific experiment's needs. 