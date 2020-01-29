Current list of commands
========================

This is an alphabetical list of the commands in [pub_command_set.py](https://github.com/Schlumberger/distpy/blob/master/distpy/calc/pub_command_set.py), it is
used only for generating the documentation and is not a viable
processing flow.


abs
---

Take the absolute value of the input

argmax
------

Index of the maximum value in each row or column.

`axis`
:   The axis to apply an operation to, typically in distpy axis=0 for
    depth and axis=1 for time\
    default : -1

butter
------

Setup a Butterworth filter using `scipy.signal.butter()` and apply it
using `scipy.signal.filtfilt()`

`order`
:   The order for a filter calculation such as the Butterworth filter\
    default : 5

`type`
:   The type of a filter which can be lowpass, highpass, bandpass, or
    bandstop\
    default : lowpass

`padtype`
:   The type of end-effect control on a filter, see
    `scipy.signal.filtfilt`\
    default : even

`prf`
:   The pulse repetition frequency in Hz (one over the time sample
    rate). This is automatically defined from the configuration. \
    default : 10000

`freq`
:   A frequency in Hz\
    default : 200.0

clip
----
Clip the data so that all subsequent operations operate on a small
window.

`xaxis`
:   A numpy vector of distances along the fibre\
    default : None

`taxis`
:   A numpy vector of times associated with columns of data\
    default : None

`xmin`
:   A minimum value on the x-axis\
    default : None

`xmax`
:   A maximum value on the x-axis\
    default : None

`tmin`
:   A minimum value on the time-axis\
    default : None

`tmax`
:   A maximum value on the time-axis\
    default : None

countpeaks
----------

Couting peaks in a signal using `scipy.signal.findpeakscwt()`.

`sta`
:   The short-term average window-length in samples\
    default : 50

`lta`
:   The long-term average window-length in samples\
    default : 200

destripe
--------

Remove vertical stripes from the data using `extra_numpy.destripe()`.

diff
----

Simple differencing using the `window_length` as the offset.

`window_length`
:   The length of a running mean window\
    default : 5

`axis`
:   The axis to apply an operation to, typically in distpy axis=0 for
    depth and axis=1 for time\
    default : -1

downsample
----------

Downsampling to reduce the data size.

`xsample`
:   The level of downsampling in the x-directioin\
    default : 1

`tsample`
:   The level of downsampling in the time-direction\
    default : 1

down_wave
--------

Calculate the down-going waves using `extra_numpy.down_wave()`. Note that
the data should be 2D FFTd before this command and are returned as
complex values.

fft
---

Compute the Fast Fourier Transform (FFT) of the data along the requested
axis.

`axis`
:   The axis to apply an operation to, typically in distpy axis=0 for
    depth and axis=1 for time\
    default : -1

gaussian
--------

Applies a 2D Gaussian blurring filter using
`scipy.signal.ndarray.gaussianfilter()`.

`xsigma`
:   A standard deviation in the x-direction\
    default : 1.0

`tsigma`
:   A standard deviation in the time direction\
    default : 1.0

`xorder`
:   In a 2D filter this is the order in the x-direction\
    default : 5

`torder`
:   In a 2D filter, this is the order in the t-direction\
    default : 5

ifft
----

Compute the Inverse Fast Fourier Transform (IFFT) of the data along the
requested axis.

`axis`
:   The axis to apply an operation to, typically in distpy axis=0 for
    depth and axis=1 for time\
    default : -1

real
----

Take the real value of the input

runningmean
-----------

A 1D running mean averaging filter, using the `extra_numpy.running_mean()`.

`window_length`
:   The length of a running mean window\
    default : 5

`axis`
:   The axis to apply an operation to, typically in distpy axis=0 for
    depth and axis=1 for time\
    default : 0

macro
-----

Create a macro containing sub-commands

`command_list`
:   A list of sub-commands collected in a single macro

medianfilter
------------

Applies a 2D square median filter using `ndimage.medianfilter()`.

`distance`
:   The number of samples in a median filter\
    default : 3

multiply
--------

Elementwise multiply, the output data-type will be the same as thaat of
the data entering in the inuid. This data is multiplied by data provided
in the gatheruids

multiple_calcs
-------------

Perform multiple calculations using the `extra_numpy.reduced_mem()` system.

`low_freq`
:   A list of low frequency values for band-pass windows in Hz\
    default : None

`high_freq`
:   A list of high frequency values for band-pass windows in Hz\
    default : None

`func`
:   Either `rms_from_fft` or `te_from_fft`

peak_to_peak
----------

The maximum peak-to-peak difference with the maximum and minimum
separated by less than the defined `window_length`. This reduces the data
from 2D (x,t) to a trace (x).

`window_length`
:   The length of a running mean window\
    default : 5

rms_from_fft
----------

Calculate the RMS energy between two frequencies.

`low_freq`
:   A list of low frequency values for band-pass windows in Hz\
    default : None

`high_freq`
:   A list of high frequency values for band-pass windows in Hz\
    default : None

sum
---

Sums the data along the specified axis, reducing from 2D to 1D using
`numpy.sum()`.

`axis`
:   The axis to apply an operation to, typically in distpy axis=0 for
    depth and axis=1 for time\
    default : 1

sta_lta
------

Short-term average (STA) divided by long-term average (LTA). This
transform highlights onset and so often forms part of an automated pick
or edge-detection.

`sta`
:   The short-term average window-length in samples\
    default : 50

`lta`
:   The long-term average window-length in samples\
    default : 200

thumbnail
---------

Create a thumbnail image of the current 2D processed data in the
specified format.

`directory_out`
:   The subdirectory where results will be written\
    default : NONE

`format`
:   The format of the picture output\
    default : png

`cliplevel`
:   The number of standard devaitions about the mean for plotting
    thumbnails\
    default : 1.0

up_wave
------

Calculate the up-going waves using `extra_numpy.up_wave()`. Note that the
data should be 2D FFTd before this command and are returned as complex
values.

velocity_map
-----------

Calculate the phase velocity at each pixel in a 2D FFT space.

velocity_mask
------------

Construct a phase-velocity filter in 2D space. The input should be from
the `velocity_map` command.

`min_velocity`
:   The minimum phase velocity\
    default : 1400

`max_velocity`
:   The maximum phase velocity\
    default : 1600

wiener
------

2D Wiener filter. See `scipy.signal.wiener`.

`xdir`
:   Wiener filter length in the x-direction\
    default : 5

`tdir`
:   Wiener filter length in the t-direction\
    default : 5

`noisePower`
:   The noise power in the Wiener filter\
    default : None

write_witsml
-----------

Write out to the WITSML/FBE format, suitable for loading into viewers
such as Techlog or Petrel.

`directory_out`
:   The subdirectory where results will be written\
    default : NONE

`xaxis`
:   A numpy vector of distances along the fibre\
    default : None

`data_style`
:   A string identifier for the data inside the WITSML file\
    default : NONE

`low_freq`
:   A list of low frequency values for band-pass windows in Hz\
    default : None

`high_freq`
:   A list of high frequency values for band-pass windows in Hz\
    default : None

JSON example
------------

    {
        "command_list": [
            {
                "name": "abs",
                "uid": 1,
                "in_uid": 0
            },
            {
                "name": "argmax",
                "uid": 2,
                "in_uid": 0
            },
            {
                "name": "butter",
                "uid": 3,
                "in_uid": 0
            },
            {
                "name": "clip",
                "uid": 4,
                "in_uid": 0
            },
            {
                "name": "count_peaks",
                "uid": 5,
                "in_uid": 0
            },
            {
                "name": "destripe",
                "uid": 6,
                "in_uid": 0
            },
            {
                "name": "diff",
                "uid": 7,
                "in_uid": 0
            },
            {
                "name": "downsample",
                "uid": 8,
                "in_uid": 0
            },
            {
                "name": "down_wave",
                "uid": 9,
                "in_uid": 0
            },
            {
                "name": "fft",
                "uid": 10,
                "in_uid": 0
            },
            {
                "name": "gaussian",
                "uid": 11,
                "in_uid": 0
            },
            {
                "name": "ifft",
                "uid": 12,
                "in_uid": 0
            },
            {
                "name": "real",
                "uid": 13,
                "in_uid": 0
            },
            {
                "name": "running_mean",
                "uid": 14,
                "in_uid": 0
            },
            {
                "name": "macro",
                "uid": 15,
                "in_uid": 0
            },
            {
                "name": "median_filter",
                "uid": 16,
                "in_uid": 0
            },
            {
                "name": "multiply",
                "uid": 17,
                "in_uid": 0
            },
            {
                "name": "multiple_calcs",
                "uid": 18,
                "in_uid": 0
            },
            {
                "name": "peak_to_peak",
                "uid": 19,
                "in_uid": 0
            },
            {
                "name": "rms_from_fft",
                "uid": 20,
                "in_uid": 0
            },
            {
                "name": "sum",
                "uid": 21,
                "in_uid": 0
            },
            {
                "name": "sta_lta",
                "uid": 22,
                "in_uid": 0
            },
            {
                "name": "thumbnail",
                "uid": 23,
                "in_uid": 0
            },
            {
                "name": "up_wave",
                "uid": 24,
                "in_uid": 0
            },
            {
                "name": "velocity_map",
                "uid": 25,
                "in_uid": 0
            },
            {
                "name": "velocity_mask",
                "uid": 26,
                "in_uid": 0
            },
            {
                "name": "wiener",
                "uid": 27,
                "in_uid": 0
            },
            {
                "name": "write_witsml",
                "uid": 28,
                "in_uid": 0
            }
        ]
    }
