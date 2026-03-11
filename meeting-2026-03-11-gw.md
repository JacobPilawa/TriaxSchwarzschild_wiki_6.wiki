# Context

* Playing around with single schecter fits for the GSMF to see if things are a bit easier to deal with.


## Diagnostics

#### Fiducial Case (Case A)

* I started by swapping out the double schechter for a single schechter, and have the following choices in the GSMF fitting:
	* Limiting input puts to z<0.05, log(Mstar) > 10 --> sampling 1000 points from this space
	* No Leja constraints
	* volume factor = 0.7 * 1000 / 158489 (accounting for 1/1000th sampling)
	* prior_ranges = 
    	* 'logphi':   [-6.0, -2.0],
    	* 'logMstar': [8.0, 12.0], 
    	* 'alpha':    [-2.0, 3.0]  

|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_gsmf.png]]|


#### Small prior adjustment (Case B)

* It seemed like the posterior for logphi wanted to be a bit higher, so I increased the prior ranges on 'logphi' to [-6.0, -1.0], but keeping everything else the same:
	* We're really getting somewhere with this!

|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_logphi_m6_m1_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_logphi_m6_m1_gsmf.png]]|

#### Adjusting catalog cuts (Case C)

* Given how the above set of posteriors and GSMF samples looked, I  wanted to include a large set of points with less strict cuts. For this case, I've simply changed the lower mass limit to 1e9 Msun (and adjusting the volume factor accordingly):
	* At least in this test, it seems like changing the low mass limit to 1e9 flattens out the low mass end of the Schecter function, and the high mass end vastly overpredicts the Leja+20 z=0 curve. 
	
|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_C_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_C_gsmf.png]]|


#### Adjusting number of sampled galaxies (Case D)

* Everything is the same as in Case C, but I'm now using 10000 samples instead of 1000 (and adjusted the volume factor):
	* Relatively to Case C, there's very little change in the GSMF samples, though the results from Case C with fewer galaxies have understandably larger uncertainties. For quick iteration, we're probably fine to stick with 1000 galaxies, so I'll stick with that.
	
|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_D_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_D_gsmf.png]]|


#### Adjusting redshift range (Case E)

* I've gone back to 1000 galaxies sampled, and I've also gone back to log(Mstar)=10 for the lower mass cutoff. In this test, I've changed the redshift cutoff to be z<0.1 , rather than z<0.05:
	* The results here are still looking reasonable! It does have me worried about the dependence on the lower mass limit, though, so I want to try another case where I go back to 1e9 Msun as the lower bound, which I will do in Case F.

|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_E_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_E_gsmf.png]]|

#### Adjusting redshift and mass range (Case F)

* As mentioned above, this is identical to Case E, but I've changed the lower mass bound from my catalog to 1e9 Msun:
	* Surprisingly, this is looking better than the case above where I changed the mass range. It's definitely picking up on the broad shape of the curve, and not massively over/under predicting the high/low mass ends of the GSMF. 

|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_F_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_F_gsmf.png]]|


#### Fully open mass and redshift range (Case G)

* The above test made me curious about opening up (M, z) to the full parameter space of our catalog, but still downsampling. I've increased the number of sampled galaxies to 5000 and have made no cuts on the mass and redshift for this test.
	* A bit hard to make sense of this result, in part because I think this is not the intended way that Leja would suggest to do this calculation. I'm working through how Leja did this now, where it seems like they were instead fitting for coefficients of polynomials describing the evolution in parameters over redshift? 

|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_G_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_G_gsmf.png]]|


#### Trying an intermediate redshift case (Case H)

* Rather than throwing the full catalog at the wall, I though an interesting test would be to define a "shell" of redshift from my catalog to see if we can get a correct general trend in the GSMF evolution. To do this, I've limited once again to:
	* 1000 galaxy samples
	* z=[0.18,0.22]
	* log(Mstar) > 9


|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_H_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_H_gsmf.png]]|

#### Low redshift, no mass restriction (Case I)

* I had the idea to do a "faux" Leja style GSMF, where instead of parametrizing the evolution, I just divide the data into a variety of redshift bins and compute the individual GSMF for each set of data. This will give me, in genearl terms, the rough GSMF evolution implied by our data. 
	* However, before going straight to that case, I wanted to try limiting my catalog to local sources but NOT placing restrictions on the stellar mass, just to see how badly the low mass data is affecting our results. So in this set of plots:
		* I'm basically taking Case A and removing the stellar mass restriction.

* I'm actually stunned at the leve of agreement here. The low mass end is likely being underpredicted due to sampling effects, but this is frankly fantastic in my opinion.


|Posteriors|GSMF Samples|
|---|---|
|[[images/260311/260311_fiducial_single_schechter_fit_case_I_posterior.png]]|[[images/260311/260311_fiducial_single_schechter_fit_case_I_gsmf.png]]|

#### Trying a "faux-continuous" version 

* Given some of the results above, I wanted to try one quick test where I bin the catalog by redshift, and run the GSMF fitter on each redshift shell. This is similar in spirit to the Leja approach, but the Leja approach bakes in the parameter evolution into their fitter. Here, we're just doing this discretely as a rough approximation:

|plot|z=(0,0.05)|z=(0.05,0.1)|z=(0.1,0.15)|z=(0.15,0.2)|z=(0.2,0.25)|z=(0.25,0.3)|z=(0.3,0.35)|z=(0.35,0.4)|z=(0.4,0.45)|z=(0.45,0.5)|z=(0.5,0.55)|z=(0.55,0.6)|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|Posteriors  |[[images/260311/shell_0_z0.00_to_0.05_posterior.png]]|[[images/260311/shell_1_z0.05_to_0.10_posterior.png]]|[[images/260311/shell_2_z0.10_to_0.15_posterior.png]]|[[images/260311/shell_3_z0.15_to_0.20_posterior.png]]|[[images/260311/shell_4_z0.20_to_0.25_posterior.png]]|[[images/260311/shell_5_z0.25_to_0.30_posterior.png]]|[[images/260311/shell_6_z0.30_to_0.35_posterior.png]]|[[images/260311/shell_7_z0.35_to_0.40_posterior.png]]|[[images/260311/shell_8_z0.40_to_0.45_posterior.png]]|[[images/260311/shell_9_z0.45_to_0.50_posterior.png]]|[[images/260311/shell_10_z0.50_to_0.55_posterior.png]]|[[images/260311/shell_11_z0.55_to_0.60_posterior.png]]|
|GSMF Samples|[[images/260311/shell_0_z0.00_to_0.05_gsmf.png]]|[[images/260311/shell_1_z0.05_to_0.10_gsmf.png]]|[[images/260311/shell_2_z0.10_to_0.15_gsmf.png]]|[[images/260311/shell_3_z0.15_to_0.20_gsmf.png]]|[[images/260311/shell_4_z0.20_to_0.25_gsmf.png]]|[[images/260311/shell_5_z0.25_to_0.30_gsmf.png]]|[[images/260311/shell_6_z0.30_to_0.35_gsmf.png]]|[[images/260311/shell_7_z0.35_to_0.40_gsmf.png]]|[[images/260311/shell_8_z0.40_to_0.45_gsmf.png]]|[[images/260311/shell_9_z0.45_to_0.50_gsmf.png]]|[[images/260311/shell_10_z0.50_to_0.55_gsmf.png]]|[[images/260311/shell_11_z0.55_to_0.60_gsmf.png]]|

* I have also extracted the individual GSMFs and the parameters (note that some have very non-gaussian/incompletely sampled posteriors):

|GSMFs|Posterior Evolution|
|---|---|
|[[images/260311/gsmf_master_comparison.png]]|[[images/260311/parameter_evolution.png]]|


### Trying to bake in the redshift evolution

* Up to now, it's my understanding on the code that I am essentially doing a single-redshift version of the full Leja prescription, and I should instead parametrize logphi/logMstar/alpha as a function of redshift, and fit for the coefficients of this evolution.
* As a first pass, I attempted to do this assuming linear evolution of the parameters as a function of redshift, giving six parameters to fit.
	* logphi(z) = logphi_0 + beta_phi * z
	* logMstar(z) = logMstar_0 + beta_M * z
	* alpha(z) = alpha_0 + beta_alpha * z

* Results coming soon! I found a small bug shortly after posting this.