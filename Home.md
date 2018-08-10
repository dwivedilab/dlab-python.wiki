# Welcome to the dlab wiki!

This repository contains the dlab python module created for the Dwivedi Brain and Language Lab by Janahan Selvanayagam (contact: seljanahan@hotmail.com).  

This module contains **3 submodules** and a **coordinates file**:
* [**io.py**](https://github.com/dwivedilab/dlab/wiki/IO.py): general use code for importing E-Prime data, PsychoPy data as well as exporting to SPSS and
* [**BEH.py**](https://github.com/dwivedilab/dlab/wiki/BEH.py): This allows importing behavioural data for easy plotting of CompQ data (Acc and RT) as well as organization for export. It also has functionality for filtering and plotting Reading Time data for SPR studies.
* [**EEG.py**](https://github.com/dwivedilab/dlab/wiki/EEG.py): This allows importing EEG data from filtered and averaged .bin files from EMSE for the creation of differences, averages, grand averages, mean amplitudes as well as plotting EEG and topomaps
 Excel

* **coordinates.xyz**: a (comma separated) text file listing 72 electrodes (BioSemi 64 electrodes + 2 Mastoids + 6 EOG electrodes) along with XYZ coordinates for the 64 electrodes. This file is referenced by EEG.py for default electrode names and coordinates.  This file can be substituted for different layouts if necessary. This file is also EEGLAB friendly