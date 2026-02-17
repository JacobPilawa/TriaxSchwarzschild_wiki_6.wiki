## Context

* Adding some miscellanenous plots/thoughts/information following the meeting on Friday with Chung-Pei.


## Diagnostics

* I've plotted the mass comparsions as a function of the LM24/Cappellari masses (instead of redshift), and here's what they look like:


|Nothing K-Corrected|Everything K-Corrected|WISE Only|K-band Only|
|---|---|---|---|
|[[images/260217/mass_vs_massdiff_nothing.png]]|[[images/260217/mass_vs_massdiff_everything.png]]|[[images/260217/mass_vs_massdiff_WISEonly.png]]|[[images/260217/mass_vs_massdiff_Konly.png]]|

* I've also created versions of some of the plots we've seen before but comparing a larger set of the masses all against one another

|Everything K Corrected|Nothing K-Corrected|WISE Only|K-Band Only|
|---|---|---|---|
|[[images/260217/corner_mass_comparison_everything.png]]|[[images/260217/corner_mass_comparison_nothing.png]]|[[images/260217/corner_mass_comparison_WISEonly.png]]|[[images/260217/corner_mass_comparison_Konly.png]]|
|[[images/260217/diff_vs_redshift_everything.png]]|[[images/260217/diff_vs_redshift_nothing.png]]|[[images/260217/diff_vs_redshift_WISEonly.png]]|[[images/260217/diff_vs_redshift_Konly.png]]|

* And I have also done some preliminary "correction factor" work both as a function of redshift and as a function of mass:
	* In these plots, I am showing the version where everything is k-corrected. I am simply fitting a line to the binned data and "correcting" the W1/W2 based masses to agree with the K-Band based masses.
	* Putting these together just before the meeting so a few things I still need to check out with respect to these plots. But a few things immediately come to mind:
		* 2MPZ doesn't go to as high of redshift; so do we just trust the correction outside of this? Do we assume a fixed stellar mass correction beyond the point where we have 2MPZ data?


#### Linear Version

* Coming soon! I quickly made a version which looked at the Cluver+14 only panel, which looks like:

|Cluver+14 Linear Version|Cluver+14 Clipped Linear Correction|
|---|---|
|[[images/260217/linear_corrected_single_panel.png]]|[[images/260217/linear_corrected_single_panel_2.png]]|

#### Cubic Version

* Running out of time before the meeting, but I had tried a version where I fit a cubic to this data and corrected it. Likely 

|Case|Plot|
|---|---|
|Original vs. z|[[images/260217/redshift_vs_massdiff_nothing.png]]|
|Original vs. z with fit|[[images/260217/redshift_vs_massdiff_nothing_with_fit.png]]|
|Original vs. M* with fit|[[images/260217/mass_vs_massdiff_nothing_with_fit.png]]|
|Corrected vs. z |[[images/260217/redshift_vs_massdiff_nothing_corrected.png]]|
|Corrected vs. M* |[[images/260217/mass_vs_massdiff_nothing_corrected.png]]|


---






