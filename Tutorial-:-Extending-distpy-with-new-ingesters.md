# Writing a new HDF5 ingester
There are a lot of different HDF5 formats being used for DAS, so it's likely that you will come across one that is not in the current **distpy** package. This tutorial goes through the process of creating a **distpy** ingester from an unknown *.h5 file-type.


## Analysing an HDF5 file
The [HDF5 format](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) always contains data stored in labelled blocks. This means that inside the file there is a structure similar to a directory structure.

To access this structure, **distpy** offers the 'distpy.io_help.h5_helpers()' function.

The following code snippet can be used to interrogate:
```
import distpy.io_help.h5_helpers
import h5py
import os

filename = 'myUnknownFormat.h5'
basepath =  'no_path_yet'

readObj = h5py.File(filename,'r')
distpy.io_help.h5_helpers.list_keys(readObj,basepath)
```

If the file follows the PRODML style from Energistics, the result should look something like:
```
/Acquisition
/Acquisition/FacilityCalibration[0]
/Acquisition/FacilityCalibration[0]/Calibration[0]
/Acquisition/FacilityCalibration[0]/Calibration[0]/LocusDepthPoint     (2486,)
/Acquisition/Raw[0]
/Acquisition/Raw[0]/RawData     (60000, 2486)
/Acquisition/Raw[0]/RawDataTime     (60000,)
```

