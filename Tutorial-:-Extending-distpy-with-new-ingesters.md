# Writing a new HDF5 ingester
There are a lot of different HDF5 formats being used for DAS, so it's likely that you will come across one that is not in the current **distpy** package. This tutorial goes through the process of creating a **distpy** ingester from an unknown *.h5 file-type.


## Analysing an HDF5 file
The [HDF5 format](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) always contains data stored in labelled blocks. This means that inside the file there is a structure similar to a directory structure.