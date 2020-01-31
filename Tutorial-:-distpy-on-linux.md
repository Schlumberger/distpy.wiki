# Creating thumbnail plots on a Linux Cluster
Python can be installed in many different ways for Linux Clusters and your local IT team can probably advise if your system differs to this example.

In this example we are going to assume that we can create custom environments using [`conda`](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html), and that job submission to the cluster is managed by the [slurm workload manager](https://slurm.schedmd.com/overview.html).

To create a python environment (adjusting directory names as needed):
```
conda create -p /scratch/myusername/python_for_distpy python=3.7
```

Activate the environment on the head node using bash, so that distpy can be installed:
```
source activate /scratch/myusername/python_for_distpy
pip install distpy
```

This environment is now available to activate from within our `slurm` script. Which contains something like:
```
#!/bin/sh
#SBATCH -n 64

source activate /scratch/myusername/python_for_distpy
python CASE01.py
```

Here we are using the example file `CASE01.py`