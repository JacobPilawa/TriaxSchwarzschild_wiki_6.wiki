# Context



## Black Hole Mass Function Calculation

* We were feeling more comfortable with our stellar mass calculation from the AllWISE/unWISE W1 and W2 that we saw on the [previous page](https://github.com/JacobPilawa/TriaxSchwarzschild_wiki_6/wiki/meeting-2025-11-04-gw). The AllWISE w1mpro and w2mpro are given in the WISExSUPERCOSMOS galaxy catalog, so I can apply our stellar mass estimation method to this data to obtain stellar mass estimates for the ~18 million galaxies.
* To seed the galaxies with SMBH's, I assume that their stellar mass is given by the Cluver+14 relation:

```math
L(band)/L_\odot = 10^{-0.4(M(band) - M_\odot(band))}
```


```math
\log(M/L) = -0.030 - 1.960\,(W1 - W2)
```

```math
M^{*}_{AllWISE} = L_{AllWISE} \times \Upsilon_{ALLWise}
```

* With these stellar masses, I place an SMBH in each galaxy. The mass of the SMBH is drawn from a normal distribution centered at log(Mbh) = 8.46 + 1.05(log10(Mstar) - 11) with standard deviation of 0.34 (dex). That is to say, the black holes mapped to galaxies have masses given by:

```math
\log_{10} M_{\rm BH} \sim \mathcal{N}\Big(\mu = 1.05\left( \log_{10} (M_\star) - 11\right) + 8.46, \;\sigma = 0.34\Big)
```

* There are a few things about the stellar mass calculation that I am planning to refine:
	* This assumes that every galaxy has the same Mstar-->Mbh relationship (e.g., I am assuming bulge fraction = 1 for all galaxies). We can likely refine this with the B/R/W1/W2 photometry to get better bulge fractions.
	* I have not done any k-corretions on the magnitudes nor the colors. These are likely small but not negligible for the W1 and W2 bands.

* For the BHMF calculation, there are also a few things I am asserting/assuming:
	* The fraction of sky area I'm assuming is 0.68*41,253 = 28,052 square degrees. This comes from Bilicki's final sky map, which says that 68% of the sky remains after their masking. I'm assuming that the volume is out to the maximum redshift object (which I've been cutting at z=0.45 based on their text just before Sect 4).
	
* With these caveats in mind, I tried a few different ways of calculating the BHMF, presented below:
	* Simplest BHMF Calculation
	* 1/Vmax Result
	* 1/Vmax Result with Upper and Lower Magnitude Limits
	
#### Simplest BHMF Calculation Result

* The most straightforward way to calculate the BHMF is to count up all the SMBHs in a given mass bin, and divide the counts in that bin by the survey volume:
	* The bin width is 0.2 dex.
	* The full survey volume is obtained from a sphere with radius ~1722 Mpc (comoving distance to z=0.45). The total volume is thus 2.1e10 Mpc^3, but only ~68% of the sky is accessible, so this is actually 1.45e10 Mpc^3.
	* The mass function is thus:

```math
\Phi = \frac{\textx{counts}}{\text{(bin width)}\text{(survey volume)}}
```

* The result from this calculation (along with Eq. 3 from Emily's paper [though I think the parameters quoted are not correct]):
	 * Given how crude of a method this is, I'm quite happy with the overall shape here. The low end is likely undercounted due to the lack of weighting by 1/Vmax (and therefore we're missing lots of faint sources)
	 * Note that the WISExSUPERCOSMOS data throw out the brightest sources, so I'm not surprised to see disagreement at the massive end too (though I'm a bit surprised that it's overpredicted, but again we're doing a strange normalization here), so maybe not the worst result.

|Simplest BHMF Calculation (z between 0.001 and 0.45)|Simplest BHMF Calculation (z between 0.001 and 0.1)|
|---|---|
|[[images/251110/simplest.png]]|[[images/251110/simplest_z0p1.png]]||


#### 1/Vmax Result



#### 1/Vmax Result with Upper and Lower Magntiude Limits



---

## A NOTE ON THE SECTION BELOW

* This section is a copy of the work on from the bottom of [this page](https://github.com/JacobPilawa/TriaxSchwarzschild_wiki_6/wiki/meeting-2025-11-04-gw). I wanted to include it here since we never got a chance to discuss the results here. 

### Crossmatching with WISE2MBH and Siudek+24

* With the MASSIVE galaxy W1 and W2 obtained from AllWISE/unWISE, I cross matched the WISE2MBH and Siudek catalog with our MASSIVE galaxies. Note that I'm including all of the galaxies here (even the 3 noted above with very strange W1 and stellar masses).

#### Matching with Siudek

* Only 3/115 MASSIVE galaxies are included in the Siudek value-added catalog. Their data are in this table:

|    | Name     |   WISE2MBH_Z |   SIUDEK_z |   emily_estimate |   allwise_Mstar_Cluver14 |   unwise_Mstar_Cluver14 |   WISE2MBH_LOGSM |   SIUDEK_logM |
|---:|:---------|-------------:|-----------:|-----------------:|-------------------------:|------------------------:|-----------------:|--------------:|
| 35 | NGC 1600 |     0.015824 |  0.0157116 |          11.9151 |                  11.1381 |                 10.8686 |          11.1384 |       11.1911 |
| 80 | NGC 4816 |     0.023083 |  0.0230616 |          11.5917 |                  11.1403 |                 10.9293 |          11.1233 |       11.3017 |
| 81 | NGC 4839 |     0.02448  |  0.0245265 |          11.8465 |                  11.1864 |                 10.9563 |          11.2071 |       11.3294 |


#### Matching with WISE2MBH

* 110/115 of the MASSIVE Galaxies are in WISE2MBH, but the final sample I'm comparing here is 107/115 of the galaxies. I've removed three additional galaxies which had weird looking W1 measurements from above along with the 5 non-matches. The galaxies which are removed are:
	* NGC 0910 (strange W1)
	* NGC 4472 (strange W1)
	* NGC 4649 (strange W1)
	* UGC 01389 (non-match)
	* NGC 0890 (non-match)
	* NGC 1497 (non-match)
	* NGC 2256 (non-match)
	* NGC 7426 (non-match)
	
* From the 107/115 sample, two galaxies stood out as having very discrepant stellar masses compared with the WISE2MBH values. I've also removed these two from the comparison below, since there's likely something going on with them that I don't fully understand yet. These galaxies are listed below along with their data:
	* NGC 5252
	* NGC 4486
	
|    | Name     |   WISE2MBH_Z |   SIUDEK_z |   emily_estimate |   allwise_Mstar_Cluver14 |   unwise_Mstar_Cluver14 |   WISE2MBH_LOGSM |   SIUDEK_logM |
|---:|:---------|-------------:|-----------:|-----------------:|-------------------------:|------------------------:|-----------------:|--------------:|
| 88 | NGC 5252 |      0.02294 |        nan |          11.5868 |                  9.99235 |                 9.76594 |          10.4481 |           nan |
| 77 | NGC 4486 |      0.0042  |        nan |          11.5819 |                 10.2638  |                 9.86291 |          11.53   |           nan |


* We can look at the remaining set of 107/115 MASSIVE galaxies, and compare the various stellar mass estimates. 
	* NOTE: THIS IS STILL A WORK IN PROGRESS FRIDAY AFTERNOON!

|Pairplot of the MASSES|
|---|
|[[images/251104/WISE_vs_my_calculation.png]]|

---