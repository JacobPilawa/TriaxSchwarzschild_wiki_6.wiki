## Context

* Mostly have focused on populating the overleaf, but I did manage to track down the extinction for the K-band measurements (for the mass comparison of the K-band vs. Cluver+14 prescription).
* In short, I downloaded the SFD (2011) dust map which allows me to query for E(B-V) as a function of RA and Dec.
	* Assuming an R_V = 3.1, I computed the extinction A_V for the ~1 million galaxies in 2MPZ, and recomputed the stellar mass estimates with the extinction.
	* In short, there's virtually no change in our masses since the extinctions are quite small.
	
* Here's the distribution of Av values that I computed. Note that the K-band absolute magnitudes get modified by 0.11*Av (following Equation 1 from MASSIVE I):

|Av Distribution|
|---|
|[[images/251125/Av_distribution.png]]|

* And here are the updated mass comparisons:

|1-to-1|Differences|
|---|---|
|[[images/251125/revised_2mpz_masses_differences_with_extinction.png]]|[[images/251125/revised_2mpz_masses_with_extinction_for_K_band.png]]|

---