# Context

* I've downloaded the [2MASS Photometric Redshift Survey](https://ui.adsabs.harvard.edu/abs/2014ApJS..210....9B/abstract) data:
	* 934,175 galaxies with a median redshift of z=0.07; photo-z's are estimated from the ANN
	* Contains the following information (also listed here: http://ssa.roe.ac.uk//www/ssa_browser.html)
		* 2MASS_ID/WISEID/SCOSID
		* ra/dec/l/b
		* ebv, starDensity (log(density) of stars with K<14 at this position
		* j/h/k band mags and errors
		* w1/w2/b/r mags and errors
		* zSpec (if it exists) and zPhoto (from ANNz)
		
* **Main Takeaways so far**
	* There appears to be quite little overlap between the 2MPZ and WISExSCOS catalogs. At least so far, I've identified ~6000 overlapping galaxies between the two catalogs. They are preferentially at the bright end of WISExSCOS and the faint end of 2MPZ, which tracks with what the papers described (2MPZ targets brighter, nearby objects; WISExCOSMOS is for fainter, deeper galaxies).
	* The 2MPZ catalog includes wise W1 & W2 AND the 2MASS J/H/K photometry, so there's a nice opportunity to compare the masses derived from Emily's estimator vs. Cluver+14's estimator for a large sample of galaxies. One complication is that Emily's K-band magntiudes are the k_m_ext (total, extinction corrrected magnitudes), whereas the J/H/K reported in the 2MPZ catalog are the "k_msig_k20fe" magntiudes (elliptical aperture at K=20mag/arcsec sq isophote), so they are slightly different (with Emily's likely being brighter in general). With that said, the Cluver+14 masses and Emily's masses are in VERY nice agreement. I expect that if I track down the k_m_ext magntiudes, the galaxies will be brighter --> more massive --> we'd get a similar ~0.6 dex offset between the mass estimates.
	* GSMF/BHMF Takeaways:
		* The GSMFs with the combined catalog are in much better agreement (especially the low redshift bins). I'm still underestimating the GSMF that Emily quotes in her paper, but I'm quite happy with the general shape.
		* The low-redshift cutoff point only seems to affect the smallest galaxies in the GSMF, and has virtually no impact on the resulting BHMFs.
		* The shapes of the BHFs are quite nice, too, but I'm still underestimating the BHMF from Emily's paper, too. 
	* GSMF/BHMF with Mass Offset:
		* If we assume that the total masses are ~0.7 dex larger that our Cluver+14 estimates, we are nearly at the point of reproducing the GSMF and BHMF! We need to probably do a mass dependent correction which might improve things further, but we're definitely trending in the right direction.

## 2MPZ Exploration


### Broad Diagnostics

* To start things off, here are histograms of the redshifts included in the 2MPZ catalog. About 1/3 of the sources have spectroscopic redshifts that were used to train the other 2/3's of photo-z measurements. The median redshift is z~0.07 or so. 

|My Version|Figure 12 in Bilicki+14|
|---|---|
|[[images/251114/2mpz_redshifts.png]]|[[images/251114/fig12.png]]|

* I was also interested to see how much of an overlap there is betweent the 2MPZ catalog and the WISExSUPERCOSMOS catalog. Both catalogs include a column called "wiseID" by default, which is the "WISE source designation in allskysc." If I assume for now that the wiseIDs can all be taken at face value, the crossmatching of the catalogs is extremely easy and can be done based on just the wiseIDs alone. The result is that I find:
	* 5,923 sources in common between 2MPZ (~1 million total galaxies) and WISExSUPERCOSMOS (~18.5 million total galaxies). It's noteworthy that the overlapping sample is entirely confined to the brightest sources, which makes sense given the cuts to each catalog. 
	* I think it makes most sense to remove the overlapping sources not to count them twice. 
	* Here's a comparison of the W1/W2/B/R magntiudes for the different samples and their overlap, as well as plots of their redshift coverage:
	
|Magntiude Comparison|Redshift Distributions|
|---|---|
|[[images/251114/mag_comp.png]]|[[images/251114/photoz_comp.png]]|


<details> <summary> One thing to note that I'll follow up on but have not looked too closely. I've plotted the data from the two catalogs against each other for the overlapping sample as a sanity check; while the vast majority of cases are exactly equal to each othere, there are a few sources which appear to be different across catalogs. It's a very small number however. Additionally, we need to be careful if we use the B and R from the 2MPZ data. As they note in their paper, they applied the incorrect calibration for the North vs. Southern hemisphere data, and thus there are some weird offsets. Again, I need to look at this more closely still. </summary>

|Column Comparison|
|---|
|[[images/251114/column_comp.png]]|

</details>


### Mass Calculation for the 2MPZ Galaxies

* One very interesting test we can run on the 2MPZ galaxies is to test Emily's K-band stellar mass estimate equation to that of Cluver+14. 
* Essentially I grabbed the photo-z's from 2MPZ (I can fold in the proper spec-z's at some point, but this was simplest for now). I converted the photo-z's to luminosity distances assuming H0=70/Omega_M=0.3, and then used the D_L's to get the absolute K-band magnitudes. Then I can use Emily's relation to get the stellar masses:
	* The Cluver+14 calculation is the same as before. 

```{math}
M* = 11.92 - 0.49(M_K + 26)
```


* The resulting masses (and the differences) are plotted against each other here:
	* Interestingly, the agreement between these are really great, in particular between log(M) = 9 to log(M) = 12 or so. The best fitting line is quite close to 1-to-1 as well, given that we have a long tail of stellar masses well below log(M) = 8. 
	* 

|2MASS K-Band vs. Cluver WISE|Differences|
|---|---|
|[[images/251114/2mpz_masses.png]]|[[images/251114/2mpz_masses_differences.png]]|


## 2MPZxWISExSCOS GSMF and BHMF Updates

* Now that I have both the 2MPZ catalog and the WISExSCOS catalog, we can combine the two catalogs, compute stellar masses, paint in the black holes, and see the resulting mass functions. 
* Some notes on the calculation below/potential places to make revisions:
	* For simplicity, I'm using the photo-z's from the 2MPZ catalog (even though about 1/3 of those sources have spec-z's available). I can definitely swap out the proper redshifts, but for consisency/not over complicating things at this stage, I'm sticking with the photo-z's only. 
	* Throwing out the ~5900 overlapping wiseIDs from the 2MPZ catalog (sticking with the WISExSCOS data for those overlapping galaxies). Note that there are some more things to investigate for the overlapping galaxies (see above). 
	* I'm currently clipping the galaxy colors at W1-W2=[-0.2,0.6] following the recommendations from sevearl of the papers (Jarrett+23 and WISE2MBH, namely). But it's not clear we want to actually do this since we're using the Cluver+14 prescription (which DOESN'T suggest doing this).
	* I'm not sure that the K-band magntiudes quoted in the 2MPZ catalog are the same K-band magnitudes that are used for the MASSIVE comparison we had before. Specifically, it seems like the 2MASS K-band magntiudes are the "k_msig_k20fe" magnitudes, not the "k_m_ext". I think in theory I could cross-match to get the correct magntiudes, but need to verify this a bit more closely. 
	
#### Fiducial Case

* With the caveats above noted, I've computed the GSMF and resulting BHMF for a few cases below. Before showing the results, a few reminders about whats going into these plots/how they are created:
	1. From the 2MPZ catalog, grab the wiseIDs, W1, W2, and ZPHOTO measurements.
	2. From WISExSCOS, grab those same columns.
	3. Cross-match 2MPZ and WISExSCOS on wiseID, throwing out the rows from the 2MPZ data and retaining only the WISExSCOS data. 
		* The result here is roughly ~19.5 million galaxies in my data.
	4. Compute the stellar mass estimate using the Cluver+14 relation with the Jarrett+23 k-corrections:
		* This K-corrects the W1 flux and W1-W2 colors 
		* We also clip the W1-W2 colors to be between [-0.2,0.6]
		* Distances are computed from photo-z's, assuming H0=70 km/s/Mpc and Omega_m=0.3 to go from apparent to absolute magnitudes
	5. For computing the GSMF:
		* Compute maximum luminosity distance each galaxy can be placed at and still be observed, assuming a limiting W1 magntiude of W1=17.0
		* Convert this luminosity distance to a redshift, again for every galaxy. This is then the maximum redshift we could put this galaxy and still observe it. 
		* We then find the volume to this maximum redshift, and we call it Vmax. Technically we multiply this volume by 68% since this is the fraction of the sky covered by our survey (roughly). 
		* In each mass bin for the GSMF, we add up 1/Vmax for all galaxies in that bin, and divide by the bin width. That is to say, each galaxy contributes 1/Vmax of a galaxy to their mass bin (rather than just 1).
	6. For computing the BHMF:
		* Once I computed the stellar masses from Step 4 above, I "paint-in" black holes by drawing a black hole mass for each galaxy given by the relation in MM13. Specifically I draw from a Gaussian distribution centered at log(Mbh) = alpha + beta*(M*-11) [alpha and beta given in MM13], with a width of sigma=0.34 dex. 
		* The BHMF is then computed in the same manner as the GSMF, but I consider the black hole masses rather than the stellar masses. 
		

|CASE|zmin=0.000|zmin=0.001|zmin=0.002|
|---|---|---|---|
|GSMF|[[images/251114/GSMF_zmin_0.0.png]]|[[images/251114/GSMF_zmin_0.001.png]]|[[images/251114/GSMF_zmin_0.002.png]]|
|BHMF|[[images/251114/BHMF_zmin_0.0.png]]|[[images/251114/BHMF_zmin_0.001.png]]|[[images/251114/BHMF_zmin_0.002.png]]|


#### Offsetting the Mass

* We saw that, when comparing the masses derived from the Cluver+14 method to Emily's relation (using the TOTAL extinction corrected magnitudes), there was roughly a ~0.6 or ~0.7 dex offset between the masses from the Cluver+14 and K-band measurements. Specifically, the K-band were larger. 
* We can recompute the GSMF and BHMF assuming a fixed offset like this to assess the impact. In the results below, I'm adding a fixed 0.7 dex to the stellar mass from the Cluver+14 method and taking this to be the "true" mass. Thus, the black hole masses that are drawn are also from these "larger" masses.

|CASE|zmin=0.000|zmin=0.001|zmin=0.002|
|---|---|---|---|
|GSMF w/ M* Offset|[[images/251114/GSMF_offset_zmin_0.0.png]]|[[images/251114/GSMF_offset_zmin_0.001.png]]|[[images/251114/GSMF_offset_zmin_0.002.png]]|.
|BHMF w/ M* Offset|[[images/251114/BHMF_offset_zmin_0.0.png]]|[[images/251114/BHMF_offset_zmin_0.001.png]]|[[images/251114/BHMF_offset_zmin_0.002.png]]|.


## Looking into K-band magntiude Differences

* As noted above, the K-band magnitudes given in 2MPZ are the k_m_k20fe magntiudes (elliptical aperture at the 20mag/arcsec square isophote), which is distinctly different than the K-band magntiudes that are used in Emily's relation. She/the MASSIVE team have instead been using the total magntiude (k_m_ext). We saw that the effect seemed to be that we were missing some light in the plots above, and the effect is that we didn't see the same offset in masses as we saw for the MASSIVE galaxies.
* To verify this, I downloaded the 2MASS extended source catalog and compared the k_m_ext and k_m_k20fe magntiudes for all sources. It does in fact seem like the k_m_ext are about ~0.2 mag brighter than the k_m_k20fe magntiudes. This in term is leading the underestimation of the masses we saw before.
	* We might want to consider using the k_m_ext magntiudes for consistency with Emily, but just wanted to bring this up here. Here's a histogram of the differences:
	
|K-band magntiude differences|
|---|
|[[images/251114/k_differences.png]]|


#### Some follow-up questions from Chung-Pei

* Hoping to address some of the questions Chung-Pei had this morning about the K-band magnitudes. As a quick reminder, here are the various datasets I'm playing around with:
	* 2MASS XSC
	* 2MPZ
	* WISExSCOS
	
* I started by matching the WISE XSC with the 2MPZ catalog so we can compare the resulting k_m_ext vs. k_m_k20fe for the 2MPZ galaxies alone:

|k_m_ext vs. k_m_k20fe for 2MPZ galaxies|
|---|
|[[images/251114/k_comparison.png]]|


* I then found the galaxies which are in both 2MPZ and WISExSCOS. There are 5923 galaxies in common between the two catalogs.
	* Note that both catalogs quote extinction corrected magntiudes, but the two catalogs use DIFFERENT EXTINCTION CORRECTIONS! So we shouldn't expect an exact replication of the magntiudes, but they're quite close. More specifically, here is what each catalog says about the extinction correction:
		* 2MPZ: All of the magnitudes were corrected for Galactic extinction using the Schlegel et al. 1998, ApJ, 500, 525 dust maps. In the case of SuperCOSMOS, the A_λ/E(B-V) coefficients were hemisphere-dependent: ANB=4.165 and ANR=2.773 in the North (δ1950>2.5), ASB=4.011 and ANR=2.778 in the South (δ1950<2.5), and AI=2.016 for the entire sky. 2MASS J/H/K_m_k20fe magnitudes use A_λ/E(B-V) from Cardelli et al. (1989), whereas for WISE w?mpro magnitudes the coefficients are AW1/EBV=0.231 and AW2/EBV=0.194 (Flaherty et al. 2007).
		* WISExSUPERCOSMOS: 2) All of the magnitudes were corrected for Galactic extinction using the Schlegel et al. 1998, ApJ, 500, 525 dust maps, with revised coefficients derived from Schlafly & Finkbeiner 2011. In the case of SuperCOSMOS, the Aλ/E(B-V) coefficients were AB/EBV=3.44 and AR/EBV=2.23, whereas for WISE w?mpro magnitudes they were AW1/EBV=0.169 and AW2/EBV=0.130 (Indebetouw et al. 2005). Note that these coefficients were substantially revised with respect to those used for 2MPZ.

* With that caveat, here's a comparison of the W1 and W2 measurements in the two catalogs, which appear to be in excellent agreement. 

|W1 and W2 between 2MPZ and WISExSCOS|
|---|
|[[images/251114/w_comparison.png]]|


### Recomputing Stellar Masses with the Corrected K-Band magnitude

* I then went ahead and did the following:
	* Start with the 2MPZ catalog, which contains W1/W2 magnitudes and the K-band (though it has the wrong K-band to start).
	* Match the XSC to the 2MPZ catalog to swap out the K-band reported in 2MPZ (k_m_k20fe) with the K-band reported in the XSC (k_m_ext). 
	* The result is that I have the original 2MPZ W1/W2 measurements with the correct K-band (k_m_ext) taken from the XSC.
	* I then compute the stellar masses in the same way:
		* For the W1/W2, I use the Cluver+14 prescription (using photo-z's to get D_L for the absolute magntiudes).
		* For the K-band, I use the photo-z's given in 2MPZ to get a D_L, convert the apparent K-band to absolulte K-band, and then use Emily's relation. 
		
|Revised Mass Calculation|Revised Mass Differences|
|---|---|
|[[images/251114/revised_2mpz_masses.png]]|[[images/251114/revised_2mpz_masses_differences.png]]|

* Some remaining notes on the above:
	* Technically the 2MPZ catalog has a different extinction correction, so we might have to be careful when using the W1/W2 from 2MPZ vs. W1/W2 from WISExSCOS, as noted above, instead of just combining the arrays and computing. Need to check but this extinction might affect the K-band measurements, too. Just need to verify. 
	* 


---
















