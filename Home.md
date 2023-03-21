# What does EigenfFit do?
EigenFit is designed for fitting Raman map data, especially:
* data with a low signal-to-noise ratio (SNR)
* maps where the spectra at some locations contain only noise
* maps where spectra contain a mixture of peaks from different species

The code fits Lorentzian peaks to the spectra in the map at positions where each peak is expected to be present. It returns the normalised intensity results for each peak, for example for display as a heatmap, or a time series of boxplots. The intensity values can be filtered to exclude values likely to correspond to noise/ spurious fits. 

The code uses a two-pass fitting approach to select the relevant peaks to fit for each spectrum. It therefore runs more quickly (seconds-minutes) than fitting all candidate peaks to all spectra (minutes-hours), and can be used `on-the-fly'. 

# What are the pre-requisites?
EigenFit is designed to run in Jupyter notebooks using interactive widgets
(Links below accessed 21/03/2023)

* [Scikit-learn](https://scikit-learn.org/stable/index.html): `pip install -U scikit-learn`
* [lmfit](https://lmfit.github.io/lmfit-py/): `pip install lmfit`
* [BaselineRemoval](https://github.com/StatguyUser/BaselineRemoval): `pip install BaselineRemoval`
* [tqdm](https://tqdm.github.io/): `pip install tqdm`

# What kind of input data should be used?
EigenFit is designed to be used with map data in space separated .txt files. The data should have 4 columns (without headings):


`x \t y \t Raman shift (cm-1) \t Intensity (a.u.)`

This is the default map output from Renishaw Wire 3.4 software.
