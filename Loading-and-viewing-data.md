The concept for loading and visualising data is based on the Signal class in [HyperSpy](https://hyperspy.org/hyperspy-doc/current/index.html)

The original (raw) text file is always unmodified and preserved: all modifications and calculations are performed on a copy of the loaded data.

# SpectrumMap

Each Raman map is loaded as a 3D array (see **Fig. 1**):
* axis 0: x
* axis 1: y
* axis 2: Energy/ Raman shift

The data is loaded into a `SpectrumMap` object in python. The `SpectrumMap` object enables access and display of the data, and contains methods that operate on all of the data simultaneously (for example, selecting a region of interest (ROI)) or on specified spectra (for example, removing a cosmic ray event (CRE)).

![Data_proc_schematic_cube_xyshift](https://user-images.githubusercontent.com/43959073/226743372-b2174dfd-561c-4111-89e0-30a7a72e9aac.png)

**Fig. 1:** The 3D array of Raman map data

## Object structure

```
class SpectrumMap(object):
    A class to contain Raman map data, with associated pre-processing and display functions
    ...
    Input arguments
    ----------
    filename: str
        name and path of the four-column text file of Raman map data, including file extension
    Attributes
    ----------
    x_coords: numpy array
        x positions corresponding to spectra positions
    y_coords: numpy array
        y positions corresponding to spectra positions
    x_extent: int
        number of x positions at which spectra were collected
    y_extent: int
        number of y positions at which spectra were collected
        
    Subclass (_Map) for raw data: 
    raw.shift: numpy array
        the Raman shift axis corresponding to the map data
    raw.shift_extent: int
        number of shift values
    raw.map: numpy array
        3d array containing the map data (dimensions for x, y, and shift axes)
        
    Methods
    ----------
    slide_viewer(xmin=None, ymin=None):
        returns an interactive (ipywidgets) plot of the signal
        
    fix_cosmic_ray(x_pos, y_pos, spike_pos, smooth_width=10):
        repairs cosmic rays at user-defined x_pos, y_pos map positions at shift value spike_pos. 
        corrects values directly in all _Map subclasses (raw, plus ccd and clipped if created)
        returns none
    
    set_CCD_remove(pixel_position, smooth_width=10):
        removes a spike located at the same shift value (i.e. pixel position) throughout a map
        returns 'ccd' as new attribute of SpectrumMap (_Map class with shift, shift_extent, and map attributes)
        
    set_clip_range(start_shift=None, end_shift=None):
        returns 'clipped' as a new attribute of SpectrumMap (_Map class with shift, shift_extent, and map attributes)
``` 

## Example use

To load the data into a `SpectrumMap` object, specify the raw data's filename (including the path to data and the .txt extension):

`s = SpectrumMap(path/to/file/filename.txt)`

The raw data will be in a `numpy` array, as described in Fig. 1 above. It is accessible using:

`s.raw`

through which the `numpy` array, shift axis, and integer size of the shift axis are accessible:

```
s.raw
    | s.raw.map           ## 3D numpy array of intensities (x, y, shift)
    | s.raw.shift         ## 1D numpy array of shift values
    | s.raw.shift_extent  ## integer size of shift axis
```

To select a ROI between shift values `x_min` and `x_max`:

`s.set_clip_range(x_min, x_max)`

The data corresponding to the ROI will be accessible using `s.clipped`, which has attributes `map`, `shift`, and `shift_extent` (same as `s.raw`, above). 


To view the data within the ROI and view different positions using interactive widgets:

`s.slide_viewer(display='clipped')`

<img src=https://user-images.githubusercontent.com/43959073/226874921-3148db04-ad43-41c3-866c-07055a0582d5.png width=50% height=50%>

**Fig 2:** Screenshot of `s.slide_viewer` output showing widgets (bottom) for selecting (x, y) position to display


To remove a CRE in the spectrum at position `(x, y)`, affecting wavenumbers centred at `spike_pos`, and with width `spike_width`:

`s.fix_cosmic_ray(x_pos, y_pos, spike_pos, spike_width)`

This method 'fixes' the data in place, so accessing `s.raw.map`, `s.clipped.map`, `s.ccd.map`, or using `s.slide_viewer()` will return the data with the CRE repaired. This method replaces the intensity values centred at `spike_pos` with random noise between the maximum and minimum intensity values of the surrounding data unaffected by the CRE.  

If your data is affected by a dead pixel in the CCD at `pixel_pos`, or a similar consistent artefact affecting all of your spectra at the same wavenumber, this can be fixed using:

`s.set_ccd_remove(pixel_pos)`

The output data is available as `s.ccd`, which has attributes `map`, `shift`, and `shift_extent` (same as `s.raw`, above). 

**NB** the CCD pixel/ artefact needs to be removed **before** other operations. Subsequent methods will operate on the `ccd` attribute (for example, the clipped data/ CRE removal will be applied to the repaired `ccd` attribute instead of the `raw` attribute)

