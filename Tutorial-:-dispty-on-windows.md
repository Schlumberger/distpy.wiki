# Basic event detection using distpy on Windows
In this tutorial we will look at how event detectors can be constructed using **distpy**. 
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

If you've already completed the [cloud tutorial](https://github.com/Schlumberger/distpy/wiki/Tutorial-:--distpy-on-cloud), there is no difference in the python script when creating and event detector. All of the changes required to complete this case are contained in the JSON file that describes the processing flow. 

## Event detectors 
Typically events will appear as a hyperbola (microseismic event arriving from the formation) or a chevron (initiated in the cement and travelling up and down at 13,000 ft/s; or initiated on the cable and travelling up and down at 20,000 ft/s). Whatever the cause of the event, the aim in creating an event detector is to highlight, isolate and then measure the event.

Here we will make the following event detector for events on the cable:
1. **Highlight** by extracting signal travelling between 15,000 and 20,000 ft/s
2. **Isolate** by applying an STA/LTA transform to the envelope of the data, creating a strong onset signature
3. **Measure** using the peak-to-peak amplitude of the onset in the transformed data

  

