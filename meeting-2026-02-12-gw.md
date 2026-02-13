# Context

* Following up on some questions that came up in the meeting relating to k-corrections and the MASSIVE sample of galaxies.
* Takeaways:
	* My sanity checks for the k-corrections seem to check out. 
		* Specifically, the Manucci+01 paper which has K-band k-corrections seems to suggest to me that the K-correction makes the K-band measurements fainter. This is in contrast to the J and H bands. The reason for this is (sort of) explained in the Jarrett+23 paper, stating: "Similar to the NIR K band (at 2 μm), the WISE W1 3.4 μm band gets brighter with (1+z) because the “peak” stellar bump at 1.6 μm shifts longward toward the K and W1 bands,increasing their flux (relative to rest, ignoring the 4πr2 flux dilution). As shown in Figure 9, upper-left panel, the expected change in flux with redshift is well behaved, an exponential function (or power law), similar for all galaxy types. This demonstrates how most normal galaxies have the same NIR (1–4 μm) spectrum (i.e., the stellar bump from evolved, luminous K/M-type stars), nearly a “standard candle” which may be exploited in photometric-redshift studies. The kcorrection is the scale factor shown on the Y-axis; it is less"
		* The Jarrett+23 paper also explains that the W1 k-correction should have the net effect of *dimming* the galaxies. They express the W1 k-correction in terms of the rest and observed frame fluxes. They ultimately give this plot, showing that (rest flux) = (obs flux)*(factor), where factor is always less than or equal to 1. So the W1 k-correction ends up reducing the flux, and thus making the objects *fainter*. This does trade off with the color k-correction as explained below, however.
	* For the MASSIVE sample of galaxies:
		* It's not obvious to me that the MASSIVE survey galaxies are any different from other galaxies in the sample. I've included plots below showing the k-correction vs. non-k-corrected mass prescriptions, and the MASSIVE galaxies seem to be scatter sort of randomly (albeit at low redshif) among the other points.

## Diagnostic Plots/Information

#### K-Correction Sanity Checks

* First, I just wanted to sanity check that the K-corrections are being applied correctly, and this does seeem to be the case. In the Manucci+01 paper, they include this plot, showing the k-correction = K(z)-K(0) [the K-band at some redshift z relatively to rest frame K-band]:
	* Seems to show to me that the rest frame Kband K(0) = K(z) - kcorr; because kcorr is always negative, we're always subtracting a negative and thus making the K-band *fainter* after applying the k-correction. 
	* Though the Chilingrian polynomial takes on slightly different values, it should be applied the same way.

|Manucci+01|
|---|
|[[images/260212/k.png]]|

* The W1 k-correction is a bit more straightforward to see:
	* They express the W1 k-correction in terms of the rest and observed frame fluxes. They ultimately give this plot, showing that (rest flux) = (obs flux)*(factor), where factor is always less than or equal to 1. So the W1 k-correction ends up reducing the flux, and thus making the objects *fainter* as well.
	* As we'll see below (and as we saw last week), the color k-correction is ~5x as strong as the W1 k-correction, so there is a bit of tradeoff between the W1 k-correction and the W1-W2 k-correction, so the combination of the two don't strictuly reduce or raise the overall mass; it depends on the color.
	
|Jarrett+23|
|---|
|[[images/260212/w1.png]]|


* These seem to be consistent with the plots we saw in the meeting, showing that the magntiudes are in fact getting fainter after applying the k-corrections:

|W1|K-band|
|---|---|
|[[images/260210/W1_kcorr_diagnostic.png]]|[[images/260210/Kband_kcorr_diagnostic.png]]|

* I've also taken a look at the difference between the k-corrected and non-k-corrected mass prescriptions as a function of redshift, summarized in these plots:
	* Note that the upper right panel showing the "k-corrected vs. non-k-corrected" results, the data is plotted as 2d histograms but the points lie on a line defined by the product of the k-correction to W1 and the k-correction to W1-W2. 

|Jarrett+13|Cluver+14|Cluver+14 Clipped|Jarrett+23|Jarrett+23 Simple|LM24|Cappellari+13|
|----------|---------|-----------------|----------|-----------------|----|-------------|
|[[images/260212/02_WISE_jarrett13_comparison_260212_version.png]]|[[images/260212/02_WISE_cluver14_comparison_260212_version.png]]|[[images/260212/02_WISE_cluver14_clipped_comparison_260212_version.png]]|[[images/260212/02_WISE_jarrett23_comparison_260212_version.png]]|[[images/260212/02_WISE_jarrett23_simple_comparison_260212_version.png]]|[[images/260212/03_Kband_LM24_comparison_260212_version.png]]|[[images/260212/03_Kband_cappellari_comparison_260212_version.png]]|


#### MASSIVE Galaxy Diagnostics

* I've also looked a bit closer at the subset of MASSIVE galaxies. First, I've added the MASSIVE galaxies to the "k-corrected vs. non-k-corrected" plots. I've included the versions we have been staring at below, along with a second row that "zooms in" to the z=0.05 region to look at the MASSIVE galaxies.


|Case| Nothing K-Corrected | Everything K-Corrected | WISE Only K-Corrected | K-band Only K-Corrected |
|---|---------------------|------------------------|------------------------|-------------------------|
|Same as last time| [[images/260212/corrected_redshift_mass_diff_nothing.png]] | [[images/260212/corrected_redshift_mass_diff_everything.png]] | [[images/260212/corrected_redshift_mass_diff_WISEonly.png]] | [[images/260212/corrected_redshift_mass_diff_Konly.png]] |
|Zoomed to highlight MASSIVE | [[images/260212/corrected_redshift_mass_diff_nothing_with_massive.png]] | [[images/260212/corrected_redshift_mass_diff_everything_with_massive.png]] | [[images/260212/corrected_redshift_mass_diff_WISEonly_with_massive.png]] | [[images/260212/corrected_redshift_mass_diff_Konly_with_massive.png]] |

* I've also briefly looked at some of the measurements of the MASSIVE galaxies vs. the rest of the sample; aside from being very close and very bright, it't not obvious that there is anything else special about these galaxies. Sure, there are relatively few galaxies that have similar parameters, but MASSIVE galaxies are already "rare," so the variation we do see is unsurprising to me:
	* This plot is a simple set of histograms showing some of the MASSIVE galaxy data vs. the rest of the distribtuions. Note that I am not techncially doing anything with the W2 obs --> rest frame conversion, so these panels are identical to one another.
	
|MASSIVE|
|---|
|[[images/260212/photometric_distributions_comparison_extended.png]]

---