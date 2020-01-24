# Writing extensions to distpy whilst protecting intellectual property
In creating **distpy** as a permissive [Open Source](https://github.com/Schlumberger/distpy/blob/master/LICENSE) project, we also wanted a way to continue extending it with proprietary algorithms and to allow the development of proprietary signal processing flows.

The second of these is enabled by the capture of the signal processing flows in JSON format externally to the licensed code. 
This tutorial covers the first aspect, the extension of the **distpy** command set with custom commands.

