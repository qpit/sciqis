# Analyse measurements of squeezed light

In this exercise you will get exposure to a few methods often encountered when processing and analysing experimental data, such as 
* reading and writing data from/to disk
* handling proprietary data formats
* visually inspecting data to understand what they tell
* "massaging" data to bring out the features you're looking for (in a rigorous, responsible way, of course)
* doing spectral analysis of time-series data
* curve-fitting


1. Download data from [this Dropbox link](https://www.dropbox.com/scl/fo/1dxu97vp9f7vioe9atj7g/AOiqbbVhRn-iOqWwHyzwkZQ?rlkey=qpuxehyvenzmyl7747byxnu15&dl=0) and put them somewhere near your sciqis environment (probably best not to put it inside the git repository itself). These are (partial) data from the papers [Compact, low-threshold squeezed light source](https://opg.optica.org/abstract.cfm?uri=oe-27-26-37877) by Jens Arnbak et al., and [Distributed quantum sensing in a continuous-variable entangled network](https://www.nature.com/articles/s41567-019-0743-x) by Xueshi Guo et al. (the full dataset for the latter paper is on [DTU Data](https://doi.org/10.11583/DTU.9988805.v1)).
2. Spend 5-10 minutes on reading the introduction in the [Data analysis and processing of real squeezing data](analyse-squeezing-data.ipynb) notebook and the linked Wikipedia article (if you're not quite sure what squeezed light is).
3. Sit together with your neighbour and go slowly through the notebook. Discuss every single line of code – what does it do and why? It can be useful to inspect the variables and methods e.g. by printing them. Any time you are not sure what a line does or why I wrote it that way, you should ask for me.\
4. Investigate the data on your own or with your neighbour, for example the steps suggested below. You are also welcome to investigate the provided data in any other way you find interesting.
    - (Jens:) In Jens' data, load the "5MHz..." files and repackage them into an HDF5 file together with metadata and the power values obtained from the file names.
    - (Jens:) Reproduce the figure `power_scaling.png` (located in the data folder): Calculate the noise variance for each of the traces and do a fit to the model for OPO squeezing variance.
    - (Xueshi:) Load all of Xueshi's data using `lecroy.read()` and repackage them into an HDF5 file.
    - (Xueshi:) On the raw time traces of squeezing and anti-squeezing, try to create and apply a filter that can remove the strong oscillation at around 28 MHz. Look into e.g. `firwin`, `iirwin`, `lfilter` or other methods of `scipy.signal`.
    - (Xueshi:) Calculate the averaged spectra of the data. You can consider each of the {electronic, shotnoise, squeezing, antisqueezing} to have been acquired under constant conditions, so it is okay to average all the traces for each channel. Look into `rfft` and `rfftfreq` of `scipy.fft` and/or `periodogram` and `welch` of `scipy.signal`. Look both at spectra for the individual channels and the sum of the four channels.
    - (Xueshi:) Try to fit the model of OPO squeezing/anti-squeezing to the obtained spectra and extra fitted parameters for $x$, $\eta$, $f_{HWHM}$ and possibly $\theta$ or $\sigma$.