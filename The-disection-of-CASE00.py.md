`CASE00.py` can be found in the 'python_examples' directory and provides the skeleton example for running a **distpy** workflow. It can be used as a guide to running on [Windows](https://github.com/Schlumberger/distpy/wiki/Tutorial-:-dispty-on-windows), Linux clusters, or [Cloud](https://github.com/Schlumberger/distpy/wiki/Tutorial-:--distpy-on-cloud).
 Here we disect this base-level script.


# Importing parts of the distpy package
The **distpy** package enforces the use of explict module imports, we have found that this provides robust behaviour across the many target hardware platforms, from laptop to cloud to Edge.

This means that in the top of [`CASE00.py`](https://github.com/Schlumberger/distpy/blob/master/python_examples/CASE00.py) you will have:
```
import distpy.ingesters.parallel_ingest_sgy
import distpy.controllers.parallel_strainrate_processing
import distpy.ingesters.parallel_ingest_witsml
import distpy.controllers.parallel_plots
```