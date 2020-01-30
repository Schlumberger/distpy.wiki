`CASE00.py` can be found in the 'python_examples' directory and provides the skeleton example for running a **distpy** workflow. It can be used as a guide to running on [Windows](https://github.com/Schlumberger/distpy/wiki/Tutorial-:-dispty-on-windows), Linux clusters, or [Cloud](https://github.com/Schlumberger/distpy/wiki/Tutorial-:--distpy-on-cloud).
 Here we disect this base-level script. The script `CASE00.py` is an overall controller example, suited to the case of a system with a head-node. For more distributed and automatically invoked environments see the Serverless Functions example.


# Importing parts of the distpy package
The **distpy** package enforces the use of explict module imports, we have found that this provides robust behaviour across the many target hardware platforms, from laptop to cloud to Edge. 

This means that in the top of [`CASE00.py`](https://github.com/Schlumberger/distpy/blob/master/python_examples/CASE00.py) you will have:
```
import distpy.ingesters.parallel_ingest_sgy
import distpy.controllers.parallel_strainrate_processing
import distpy.ingesters.parallel_ingest_witsml
import distpy.controllers.parallel_plots
```
There is one import for each of the steps in the typical workflow:
1. Ingesting data from an archive to a scratch or "hot" space for rapid asynchronous parallel processing. Step 1 could appear in a separate automatically invoked script (see example of Serverless Functions, where there is no controlling script)
2. Apply the signal processing chain asynchronously to each chunk of data, possibly writing results to the scratch space, the archive or some intermediate project storage space.
3.  Some or all of the results from step 2 might be useful for plotting or further signal processing. This step ingests data from WITSML. For distributed temperature data, your first step might be this one.