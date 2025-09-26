## Context

* Following up on some of the questions from email exchanges with Chung-Pei about the Zou+22 catalogs vs. the Siudek+24 catalogs.
* First, just some information on the catalogs:
	* Zou+22's data are combinations of the 9th data release of the DESI Legacy Imaging survey (~320 million objects), DES (~292 million objects), and HSC-SSP (~133 million objects).
	* Siudek+24's data are from the DESI early data release, which obtains spectroscopic information on ~1.3 million objects of the ~320 million in the full DESI 9th data release. So the Siudek data are spectroscopic redshifts and information from the spectra, rather than from 5-band imaging data. More Siduek data is likely to be released when they process DESI's DR1.

## Diagnostics

* First, here's a plot showing the sources from each catalog along with the sources in Siudek+24. Note that for DESI/DES/HSC I'm downsampling by a factor of 1000, otherwise there's an overwhelming number of points on the plot and I run into some memory issues. However I'm including ALL 1.3 million Siudek sources.
	* You can see that the Siudek+24 sources are roughly randomly sampled from the larger DESI footprint:
	* Also note that my figure seems to match the DESI EDR page here: https://data.desi.lbl.gov/doc/releases/edr/
	
|Sky Coverage|
|---|
|[[images/250924/reproducing_zou_figure1.png]]|


## Mass Functions

* I've tried to take the HSC-SSP, DESDR2, and DESIDR9 catalogs and turn them into stellar mass functions. I'm a bit uncertain about my process, but this is what I did:

```math
\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)
```
