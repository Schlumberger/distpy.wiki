# An architecture for asynchronous multiprocessing
Distributed Acoustic Sensing (DAS) data is huge and currently is recorded in a wide range of formats. Typical DAS signal processing can be described by a directed-graph and, generally, the same processing we apply to the first record we would like to apply to all the records. At the same time, compute hardware and storage, particularly large-scale processing and storage are in a period of transition; so sometimes we have data on network attached storage (NAS) connected to a laptop and other times we have cloud compute with blob storage. The architecture for **distpy** needed to reflect these needs.

* To handle the wide range of archive storage types and file formats we chose **ingestion** to an intermediate format of stored **numpy** arrays. 

* To allow mixed storage types we use a _`{project}`_ that maps across the set of storage types.

* To handle the wide range of hardware types we chose python and defined a coding style that is cross-platform compatible

* To provide directed-graph signal processing chains we use a Command Pattern

* To allow data processing at scale we encapsulate the processing of a single data chunk in a Worker and duplicate it across all data chunks

* To allow ingestion across large multifile data archives, we encapsulate the ingestion of a single file or blob in a Worker and duplicate it across all files or blobs

* To provide an initial capability for parallel we use python's multiprocessing in parallel controllers

* To provide CPU-enabled signal processing we chose the python cupy package

In **distpy** we break the workflow into **ingestion** and **processing**. These can be executed in a single script as in the `CASE00.py` example, or they can be separated in time and space, executed independently on different hardware.
 