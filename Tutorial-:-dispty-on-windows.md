# Tutorial : Perceptual hash unsupervised learning using distpy on Windows
In this tutorial we will look at how Perceptual Hashes can be constructed using **distpy**. 
The example is for Windows, which highlights some design choices in the coding style of the module.

In particular, **distpy** uses the following basic pattern in all ingesters, controllers and workers
```
def main():
    # do things

if __name__ == "__main__":
    main()
```
When writing python for Windows, due to the single-threaded nature of the python kernel this scheme allows the `multiprocessing` module to generate threads without starting hundreds of instances of the main kernel. 

If you use this approach in your python scripts, they will work just as well on Windows and linux and will retain the 
massively scalable feature of **distpy**. 

If you've already completed the [cloud tutorial](https://github.com/Schlumberger/distpy/wiki/Tutorial-:--distpy-on-cloud), there is no difference in the python script when generating perceptual hashes. All of the changes required to complete this case are contained in the JSON file that describes the processing flow. This enables you to PROTECT YOUR WORKFLOWS AND EXTENSIONS.

## Perceptual hashes in distpy
In general [perceptual hashes](https://en.wikipedia.org/wiki/Perceptual_hashing) are hash encodings that strongly reflect the data generating them. This is in contrast to encryption hashes which are intended to hide their origin.

In DAS the perceptual hashing augments averages, RMS, and other statistical summaries. Unfortunately perceptual hashes are less human interpretable than, say, band-limited RMS, so just plotting them tends to be unproductive. This is where machine learning (ML) techniques such as unsupervised classification come in. We can feed an ML classifier the set of hashes and have it find a small number of clusters, the cluster number of each data-point can then be viewed for interpretation in place of the hashes. For example, if a certain fluctuation in the data corresponds to, say, a particular type of flow, and the perceptual hash captures the signature of that fluctuation type, then the unsupervised learning will classify all similar hashes in a single cluster - so the final data will show everywhere that particular type of flow occurs. 

