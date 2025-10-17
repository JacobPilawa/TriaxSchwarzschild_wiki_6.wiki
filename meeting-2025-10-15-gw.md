## Context

* In the last meeting, we noticed that the matching between MASSIVE/Zou/WISE, so I decided to explore that a bit further.
* Takeaways:
	* It does appear like a large number of the MASSIVE galaxies were being matched to the wrong Zou targets (since Zou seems to miss many of the MASSIVE galaxies due to it being out of the survey footprints). Note that the mismatches weren't due to the PSF (5.5 arcsec for WISE, allegedly), but rather that the target was simply not in the survey, so the "match" was a totally different object.
	* WISE on the other hand had many more matches with the MASSIVE galaxies, but there were a few that also were missing from WISE. I've made a table below of the successful matches.
	
## Diagnostics

* First, here are two plots showing the sky locations of the different surveys vs. the MASSIVE galaxy targets:

|Without Names|With Names+WISE2MBH Sources|
|---|---|
|[[images/251015/zou_figure_1_with_massive_no_names.png]]|[[images/251015/zou_figure_1_with_massive_AND_WISE.png]]|


* I started by going through the list of MASSIVE galaxies from Table 1 of MASSIVE 1, and plotting their locations on the sky, as well as all objects form the Zou and WISE2MBH catalogs which are within 0.1 degree of the MASSIVE galaxy locations:

| A | B | C | D | E | F | G | H | I | J | K |
|---|---|---|---|---|---|---|---|---|---|---|
| [[images/251015/NGC_0057.png]] | [[images/251015/NGC_0080.png]] | [[images/251015/NGC_0128.png]] | [[images/251015/NGC_0227.png]] | [[images/251015/NGC_0315.png]] | [[images/251015/NGC_0383.png]] | [[images/251015/NGC_0393.png]] | [[images/251015/NGC_0410.png]] | [[images/251015/NGC_0467.png]] | [[images/251015/PGC_004829.png]] | [[images/251015/NGC_0499.png]] |
| [[images/251015/NGC_0507.png]] | [[images/251015/NGC_0533.png]] | [[images/251015/NGC_0547.png]] | [[images/251015/NGC_0665.png]] | [[images/251015/UGC_01332.png]] | [[images/251015/NGC_0708.png]] | [[images/251015/UGC_01389.png]] | [[images/251015/NGC_0741.png]] | [[images/251015/NGC_0777.png]] | [[images/251015/NGC_0890.png]] | [[images/251015/NGC_0910.png]] |
| [[images/251015/NGC_0997.png]] | [[images/251015/NGC_1016.png]] | [[images/251015/NGC_1060.png]] | [[images/251015/NGC_1066.png]] | [[images/251015/NGC_1132.png]] | [[images/251015/NGC_1129.png]] | [[images/251015/NGC_1167.png]] | [[images/251015/NGC_1226.png]] | [[images/251015/IC_0310.png]] | [[images/251015/NGC_1272.png]] | [[images/251015/UGC_02783.png]] |
| [[images/251015/NGC_1453.png]] | [[images/251015/NGC_1497.png]] | [[images/251015/NGC_1600.png]] | [[images/251015/NGC_1573.png]] | [[images/251015/NGC_1684.png]] | [[images/251015/NGC_1700.png]] | [[images/251015/NGC_2208.png]] | [[images/251015/NGC_2256.png]] | [[images/251015/NGC_2274.png]] | [[images/251015/NGC_2258.png]] | [[images/251015/NGC_2320.png]] |
| [[images/251015/UGC_03683.png]] | [[images/251015/NGC_2332.png]] | [[images/251015/NGC_2340.png]] | [[images/251015/UGC_03894.png]] | [[images/251015/NGC_2418.png]] | [[images/251015/NGC_2456.png]] | [[images/251015/NGC_2492.png]] | [[images/251015/NGC_2513.png]] | [[images/251015/NGC_2672.png]] | [[images/251015/NGC_2693.png]] | [[images/251015/NGC_2783.png]] |
| [[images/251015/NGC_2832.png]] | [[images/251015/NGC_2892.png]] | [[images/251015/NGC_2918.png]] | [[images/251015/NGC_3158.png]] | [[images/251015/NGC_3209.png]] | [[images/251015/NGC_3332.png]] | [[images/251015/NGC_3343.png]] | [[images/251015/NGC_3462.png]] | [[images/251015/NGC_3562.png]] | [[images/251015/NGC_3615.png]] | [[images/251015/NGC_3805.png]] |
| [[images/251015/NGC_3816.png]] | [[images/251015/NGC_3842.png]] | [[images/251015/NGC_3862.png]] | [[images/251015/NGC_3937.png]] | [[images/251015/NGC_4055.png]] | [[images/251015/NGC_4065.png]] | [[images/251015/NGC_4066.png]] | [[images/251015/NGC_4059.png]] | [[images/251015/NGC_4073.png]] | [[images/251015/NGC_4213.png]] | [[images/251015/NGC_4472.png]] |
| [[images/251015/NGC_4486.png]] | [[images/251015/NGC_4555.png]] | [[images/251015/NGC_4649.png]] | [[images/251015/NGC_4816.png]] | [[images/251015/NGC_4839.png]] | [[images/251015/NGC_4874.png]] | [[images/251015/NGC_4889.png]] | [[images/251015/NGC_4914.png]] | [[images/251015/NGC_5129.png]] | [[images/251015/NGC_5208.png]] | [[images/251015/PGC_047776.png]] |
| [[images/251015/NGC_5252.png]] | [[images/251015/NGC_5322.png]] | [[images/251015/NGC_5353.png]] | [[images/251015/NGC_5490.png]] | [[images/251015/NGC_5557.png]] | [[images/251015/IC_1143.png]] | [[images/251015/UGC_10097.png]] | [[images/251015/NGC_6223.png]] | [[images/251015/NGC_6364.png]] | [[images/251015/NGC_6375.png]] | [[images/251015/UGC_10918.png]] |
| [[images/251015/NGC_6442.png]] | [[images/251015/NGC_6482.png]] | [[images/251015/NGC_6575.png]] | [[images/251015/NGC_7052.png]] | [[images/251015/NGC_7242.png]] | [[images/251015/NGC_7265.png]] | [[images/251015/NGC_7274.png]] | [[images/251015/NGC_7386.png]] | [[images/251015/NGC_7426.png]] | [[images/251015/NGC_7436.png]] | [[images/251015/NGC_7550.png]] |
| [[images/251015/NGC_7556.png]] | [[images/251015/NGC_7618.png]] | [[images/251015/NGC_7619.png]] | [[images/251015/NGC_7626.png]] | [[images/251015/NGC_7681.png]] |  |  |  |  |  |  |


<details> <summary> And here's a table of the galaxy names, as well as whether or not they have a match in a given catalog. The punchline is that 6 out of 115 are missing from WISE, and 58 out of 115 are missing from the Zou catalog.  </summary> 

| Name | WISE? | Zou? |
|------|:------:|:----:|
| NGC_0057 | ✅ | ✅ |
| NGC_0080 | ✅ | ✅ |
| NGC_0128 | ✅ | ✅ |
| NGC_0227 | ✅ | ❌ |
| NGC_0315 | ✅ | ✅ |
| NGC_0383 | ✅ | ✅ |
| NGC_0393 | ✅ | ❌ |
| NGC_0410 | ✅ | ❌ |
| NGC_0467 | ✅ | ✅ |
| PGC_004829 | ✅ | ❌ |
| NGC_0499 | ✅ | ❌ |
| NGC_0507 | ✅ | ❌ |
| NGC_0533 | ✅ | ✅ |
| NGC_0547 | ✅ | ✅ |
| NGC_0665 | ✅ | ✅ |
| UGC_01332 | ✅ | ❌ |
| NGC_0708 | ✅ | ❌ |
| UGC_01389 | ❌ | ❌ |
| NGC_0741 | ✅ | ✅ |
| NGC_0777 | ✅ | ✅ |
| NGC_0890 | ❌ | ❌ |
| NGC_0910 | ✅ | ❌ |
| NGC_0997 | ✅ | ✅ |
| NGC_1016 | ✅ | ✅ |
| NGC_1060 | ✅ | ❌ |
| NGC_1066 | ✅ | ❌ |
| NGC_1132 | ✅ | ✅ |
| NGC_1129 | ✅ | ❌ |
| NGC_1167 | ✅ | ❌ |
| NGC_1226 | ✅ | ❌ |
| IC_0310 | ✅ | ❌ |
| NGC_1272 | ✅ | ❌ |
| UGC_02783 | ✅ | ❌ |
| NGC_1453 | ✅ | ✅ |
| NGC_1497 | ❌ | ❌ |
| NGC_1600 | ✅ | ✅ |
| NGC_1573 | ✅ | ❌ |
| NGC_1684 | ✅ | ✅ |
| NGC_1700 | ✅ | ❌ |
| NGC_2208 | ✅ | ❌ |
| NGC_2256 | ❌ | ❌ |
| NGC_2274 | ✅ | ❌ |
| NGC_2258 | ✅ | ❌ |
| NGC_2320 | ✅ | ❌ |
| UGC_03683 | ✅ | ❌ |
| NGC_2332 | ✅ | ❌ |
| NGC_2340 | ✅ | ✅ |
| UGC_03894 | ✅ | ❌ |
| NGC_2418 | ✅ | ✅ |
| NGC_2456 | ✅ | ✅ |
| NGC_2492 | ✅ | ✅ |
| NGC_2513 | ✅ | ✅ |
| NGC_2672 | ✅ | ✅ |
| NGC_2693 | ✅ | ❌ |
| NGC_2783 | ✅ | ✅ |
| NGC_2832 | ✅ | ❌ |
| NGC_2892 | ✅ | ❌ |
| NGC_2918 | ✅ | ✅ |
| NGC_3158 | ✅ | ❌ |
| NGC_3209 | ✅ | ✅ |
| NGC_3332 | ✅ | ✅ |
| NGC_3343 | ✅ | ❌ |
| NGC_3462 | ✅ | ✅ |
| NGC_3562 | ✅ | ❌ |
| NGC_3615 | ✅ | ✅ |
| NGC_3805 | ✅ | ✅ |
| NGC_3816 | ✅ | ✅ |
| NGC_3842 | ✅ | ✅ |
| NGC_3862 | ✅ | ✅ |
| NGC_3937 | ✅ | ✅ |
| NGC_4055 | ✅ | ✅ |
| NGC_4065 | ✅ | ✅ |
| NGC_4066 | ✅ | ✅ |
| NGC_4059 | ✅ | ✅ |
| NGC_4073 | ✅ | ✅ |
| NGC_4213 | ✅ | ✅ |
| NGC_4472 | ✅ | ❌ |
| NGC_4486 | ✅ | ✅ |
| NGC_4555 | ✅ | ✅ |
| NGC_4649 | ✅ | ❌ |
| NGC_4816 | ✅ | ✅ |
| NGC_4839 | ✅ | ✅ |
| NGC_4874 | ✅ | ✅ |
| NGC_4889 | ✅ | ✅ |
| NGC_4914 | ✅ | ❌ |
| NGC_5129 | ✅ | ❌ |
| NGC_5208 | ✅ | ✅ |
| PGC_047776 | ✅ | ✅ |
| NGC_5252 | ✅ | ✅ |
| NGC_5322 | ✅ | ❌ |
| NGC_5353 | ✅ | ✅ |
| NGC_5490 | ✅ | ✅ |
| NGC_5557 | ✅ | ❌ |
| IC_1143 | ✅ | ❌ |
| UGC_10097 | ✅ | ❌ |
| NGC_6223 | ✅ | ❌ |
| NGC_6364 | ✅ | ✅ |
| NGC_6375 | ✅ | ✅ |
| UGC_10918 | ✅ | ❌ |
| NGC_6442 | ✅ | ❌ |
| NGC_6482 | ✅ | ❌ |
| NGC_6575 | ✅ | ✅ |
| NGC_7052 | ✅ | ❌ |
| NGC_7242 | ✅ | ❌ |
| NGC_7265 | ✅ | ❌ |
| NGC_7274 | ✅ | ❌ |
| NGC_7386 | ✅ | ✅ |
| NGC_7426 | ❌ | ❌ |
| NGC_7436 | ✅ | ❌ |
| NGC_7550 | ✅ | ✅ |
| NGC_7556 | ✅ | ✅ |
| NGC_7618 | ✅ | ❌ |
| NGC_7619 | ✅ | ❌ |
| NGC_7626 | ✅ | ❌ |
| NGC_7681 | ✅ | ❌ |

</details>


* After applying these cuts for successful/unsuccesful matches, here's what the update mass comparison looks like:

|Confirmed Matches logMstar comparison|Confirmed Matches logMstar comparison (WITH NAMES)|
|---|---|
|[[images/251015/WITH_HISTOGRAMS_STATS.png]]|[[images/251015/WITH_HISTOGRAMS_STATS_AND_NAMES.png]]|


* For the galaxies which appear in both Zou and WISE, we can look at the redshift and stellar mass agreement a bit closer:

|Photoz Comparison|Delta M* vs. Delta z|
|---|---|
|[[images/251015/photoz_agreement.png]]|[[images/251015/deltaM_deltaZ.png]]|

##### Table of Results

* I've got tables of all the matching data on this page: https://github.com/JacobPilawa/TriaxSchwarzschild_wiki_6/wiki/meeting-2025-10-15-gw-tab
* Didn't incude it here due to page rendering issues!


## Email Follow ups


* Chung-Pei suggested a few more diagnostics over email, which I'm including here. 

#### Delta M vs. Delta Z for MASSIVE

* To start, we wanted to check out the Delta M and Delta z agreement comparing WISE and Zou to MASSIVE (and 2MRS redshfits). I wasn't able to find a table of pre-compiled redshifts for the MASSIVE galaxies, so I requeries Huchra's 2MRS data to obtain the redshifts (more specifically I obtained their "cz" column which I divde by 299,792,458 to get the redshift. The results are thus:


|MASSIVE vs. WISE|MASSIVE vs. Zou|
|---|---|
|[[images/251015/deltaM_deltaZ_WISE_MINUS_MASSIVE.png]]|[[images/251015/deltaM_deltaZ_ZOU_MINUS_MASSIVE.png]]|
|[[images/251015/photoz_agreement_WISE_2MRS.png]]|[[images/251015/photoz_agreement_ZOU_2MRS.png]]|



#### Correcting Offsets

* We also wanted to try to de-trend any of the remaining difference between MASSIVE+Zou/MASSIVE+WISE, so I've tried to do that here. The idea is:

1. Fit a line to the data.
2. Subtract away the line from the data to obtain the residuals. 
3. Recenter the residuals about the one-to-one line by adding back the raw x-value.
	- Effectively this is computing residuals and shifting the point the residual amount away from the 1-to-1 line. 
	
* The net result is shown in these panels:

|Correcting MASSIVE|
|---|
|[[images/251015/corrections.png]]|

* And here are some details about the fits/residuals:

```

======================================================================
PANEL 1: MASSIVE vs WISE2MBH
======================================================================
Fitted relationship: log(M_MASSIVE) = 9.4493 + 0.2071 * log(M_WISE2MBH)
R² = 0.0637
Pearson r = 0.2523
Slope std error = 0.0764

Residuals BEFORE correction:
  Mean = 0.6463
  Median = 0.6395
  Std = 0.1914
  RMS = 0.6740

Residuals AFTER correction:
  Mean = 0.0000
  Median = -0.0247
  Std = 0.1355
  RMS = 0.1355

======================================================================
PANEL 2: MASSIVE vs Zou+22
======================================================================
Fitted relationship: log(M_MASSIVE) = 10.1375 + 0.1443 * log(M_Zou+22)
R² = 0.1282
Pearson r = 0.3581
Slope std error = 0.0507

Residuals BEFORE correction:
  Mean = 0.5895
  Median = 0.5170
  Std = 0.3423
  RMS = 0.6817

Residuals AFTER correction:
  Mean = -0.0000
  Median = -0.0386
  Std = 0.1378
  RMS = 0.1378
======================================================================

```