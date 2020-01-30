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
3. Some or all of the results from step 2 might be useful for plotting or further signal processing. This step ingests data from WITSML. For distributed temperature data, your first step might be this one.
4. These ingested results can be plotted as waterfall plots or false colour images to aid visual interpretation.

# The JSON configuration files
The **distpy** system can be flexibly configured to the target hardware. We separate the configuration of the system from the signal processing chain configuration. The system is separately configured for each of the steps, this is because there is no restriction on carrying out all the steps on the same hardware. For example, we can have step 1 carried out on the Edge, with the data chunked and uploaded asynchronously to the compute centre on the offshore platform step 2 is then a Linux cluster compute step with the results being pass to the cloud storage; step 3 might ingest from cloud storage to a "hot" cloud data space; where step 4 is triggered as a serverless function delivering results that can be viewed from anywhere. This type of hybrid scheme is expected, and so the small overhead of specifying the same compute configuration when all 4 steps are on the same target hardware is an acceptable price to pay for the flexibility we need.

A typical configuration file will have common elements such as `"in_drive"` and `"out_drive"` corresponding to the locations of `"data"` and `"results"`, together with a `"project"` name. These can all be thought of as directories, in the case of non-directory based storage they are actually prefixes but when using **distpy** this distinction can be ignored. 

There is also a `"parallel_flag"` which can be set to `0` to disable parallel and receive more verbose output, which can be useful for testing, and a separate `"ncpu"` which is actually the number of aimultaneous asynchronous threads, but can generally be thought of as the number of available processors.

To clarify, in the case of a Linux run, the following JSON:

```
{
 "in_drive"  : "/archive/projects/",
 "out_drive" : "/scratch/myusername/",
 "project"   : "2020scr0001",
 "data"      : "sgy",
 "results"   : "sgy_data",
 "parallel_flag"  : 1,
 "ncpu"      : 128
}
```
translates to the following directory structure and hardware instruction:
```
INCOMING DATA:    /archive/projects/2020prj0001/segy/*
OUTGOING RESULTS: /scratch/myusername/2020prj0001/sgy_data/*
EXECUTE IN PARALLEL USING 128 ASYNCHRONOUS PROCESSES
```
### A brief aside on `"ncpu"`
When working with a new hardware configuration for the first time, it is worth testing each of the steps carefully. In particular the ingestion step is dominated by the file i/o, whereas the signal processing chain is dominated by compute. Depending on the design, your system may be very efficient at multiple asynchronous file i/o operations (so you can push up `"ncpu"` for step 1) or could be very poor at this (in which case `"ncpu"` set to 1 can be fastest as there is no risk of bottlenecking the file i/o). This is completely unrelated to the performance in the step 2 setting, where `"ncpu"` is usually best set to equal the number of processors available, subject to available memory per compute node. So even in the case of a single-system run like `"CASE00.py"` it is useful to have separate system configurations available for each step.

