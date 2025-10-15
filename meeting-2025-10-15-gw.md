## Context

* In the last meeting, we noticed that the matching between MASSIVE/Zou/WISE, so I decided to explore that a bit further.
* Takeaways:
	* It does appear like a large number of the MASSIVE galaxies were being matched to the wrong Zou targets (since Zou seems to miss many of the MASSIVE galaxies due to it being out of the survey footprints). Note that the mismatches weren't due to the PSF (5.5 arcsec for WISE, allegedly), but rather that the target was simply not in the survey, so the "match" was a totally different object.
	* WISE on the other hand had many more matches with the MASSIVE galaxies, but there were a few that also were missing from WISE. I've made a table below of the successful matches.
	
## Diagnostics

* First, here are two plots showing the sky locations of the different surveys vs. the MASSIVE galaxy targets:

|Without Names|With Names|
|---|---|
|[[images/251015/zou_figure_1_with_massive_no_names.png]]|[[images/251015/zou_figure_1_with_massive_with_names.png]]|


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


* And here's a table of the galaxy names, as well as whether or not they have a match in a given catalog:
	* The punchline is that 6 out of 115 are missing from WISE, and 63 out of 115 are missing from the Zou catalog. 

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

