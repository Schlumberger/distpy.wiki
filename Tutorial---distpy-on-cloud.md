# Creating Noise Logs using distpy on Azure Databricks and Datalake Gen 2

In this tutorial we will cover using **distpy** in a cloud environment. We have chosen to use Azure for the example, the source data are in SEG-Y format and stored on a Datalake Gen 2 storage.

We assume familiarity with setting up a Databricks ApacheSpark cluster and starting a Workspace.

There are 3 steps:
1. Attach the Datalake Gen 2 to the Databricks cluster
2. Create or locate configuration files
3. Run the basic script


## Step 1: Attach the Datalake Gen 2 to the Dabricks Cluster
We mount the Datalake Gen 2 store so that it appears in `dbfs:/mnt/segy/` on the Databricks cluster.
Details on mounting the storage can be found in [Microsoft's Azure documentation](https://docs.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-use-databricks-spark)


## Step 2: Create or locate configuation files

On Azure, for the SEG-Y ingestion step, the mounted datalake will be the `in_drive` for ingesting SEG-Y. The name must include the prefix `/dbfs/`, which means "data base file system", even though you will have apparently mounted to `/mnt/` in the previous step.
When generating the resulting WITSML files, the `in_drive` is the temporary storage, and the `out_drive` will be our datalake.
**distpy** has a convention of project naming, so the datalake directory should be `{projectname}/{segy_directory}` and we will create a similar `{projectname}/{ingested_directory}` structure on the temporary storage.
In this example we will assume that this is the first project at Schlumberger Cambridge Research in 2020, so our local naming convention gives us a project name of `2020scr0001`, you are free to choose any project naming convention you want this is just a root directory name for your project.
We are running in parallel and, for this example, we started a cluster with 8 cpus. You can adjust the `parallel` and `ncpu` to suit your own requested cluster.

The complete JSON for the ingestion part looks like:
```
{
 "in_drive"  : "/dbfs/mnt/segy/",
 "out_drive" : "/dbfs/tmp/hdvs/",
 "project"   : "2019scr0001",
 "data"      : "sgy",
 "results"   : "sgy_data",
 "parallel_flag"  : 1,
 "ncpu"      : 8
}
```

The `out_drive` we will set to be the local temporary storage, for example '/dbfs/tmp/hdvs/' 