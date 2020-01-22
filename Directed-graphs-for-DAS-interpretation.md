# The distpy model of interpretation flow
In **distpy** the general model involves digestion to multiple data blocks. Each block is processed by the same interpretation graph. The results are further processed and plotted and multiple entities.

## The description of processing flows as a graph
Consider the following steps:
0. Load data 
1. Perform an FFT so that we have (x,f) domain data
2. Print a quicklook thumbnail image of the originally loaded data
3. 
 

## Auto-generated pictures of processing flows
The system can be run in DOCUMENTATION_link mode, and in this case the [dot language](https://www.graphviz.org/doc/info/lang.html) is used to generate a graph, which can be used by software such as [GraphViz](https://www.graphviz.org/).

The example below shows  
![Example auto-generated graph](https://github.com/Schlumberger/distpy/blob/master/docs/example_dot.png)