# Context



* A few very brief notes on this bullet:
	* Applied mass cut to the catalog, retaining only galaxies with Mcluver > 1e8 Msun
	* Attempting to do orthogonal distance regression instead of OLS -- this seems to better capture the overall trend, rather than being pulled down by a non-uniform density of points.
	* Added a few plots showing contours rather than scatter points which make the high density regions a bit more clear, I think.
	* Cleaned up mass difference plot, and have one plot comparing M/L from Kettlety+17 vs. our M/L distribution.


## Updated Mass Comparison Plot

* I tried to create a "beautified" version of a plot showing the mass differences for the paper, and think I landed on something nice. Note that this uses the updated K-band joint relation, and the catalog has 1e8 Msun galaxies and lower removed:

* I also have a non-beautified version of another plot that might be worth showing. In GLADE+, they assume (for passive galaxies) a fixed M/L derived from Kettlety+18. I've created a plot showing our M/L distribution relative to this single value that Kettlety+18 derived.
	* Note I am excluding the lowest M/L bin from the plot here -- the Cluver routine "clips" W1-W2 color, leading to a hard-edge at low M/L values in this plot. The mean/median doesn't appreciably change, but if I include this population, there's a huge histogram bin at low masses. We can decide what to do about that later:

|Mass Differences|M/L vs. Kettlety+17|
|---|---|
|[[images/260325/mass_differences-1.png]]|[[images/260325/ml.png]]|


## Joint K-Band Relation Plot

* Switched to a pivot point of M_k = -25.6. The updated K-band relation looks like this:

|K-band|
|---|
|[[images/260325/k_band_joint.png]]|

## LM24 Mass - OLS

| Description | Scatter/Hist2D | Contours |
|-------------|----------------|----------|
| **Mass Residuals by Redshift - 4 panels** | [[images/260325/lm24_mass_filtered/mass_residuals_zbins.png]] | [[images/260325/lm24_mass_filtered_contour/mass_residuals_zbins.png]] |
| **Mass Residuals by Redshift - single panel** | [[images/260325/lm24_mass_filtered/mass_residuals_single.png]] | [[images/260325/lm24_mass_filtered_contour/mass_residuals_single.png]] |
| **Mass Diff - 4 panels, LM24 x-axis** | [[images/260325/lm24_mass_filtered/mass_residuals_lm24_x_zbins.png]] | [[images/260325/lm24_mass_filtered_contour/mass_residuals_lm24_x_zbins.png]] |
| **Mass Diff - single panel, LM24 x-axis** | [[images/260325/lm24_mass_filtered/mass_residuals_lm24_x_single.png]] | [[images/260325/lm24_mass_filtered_contour/mass_residuals_lm24_x_single.png]] |
| **Mass Diff - 4 panels, Cluver14 x-axis** | [[images/260325/lm24_mass_filtered/mass_residuals_cluver14_x_zbins.png]] | [[images/260325/lm24_mass_filtered_contour/mass_residuals_cluver14_x_zbins.png]] |
| **Mass Diff - single panel, Cluver14 x-axis** | [[images/260325/lm24_mass_filtered/mass_residuals_cluver14_x_single.png]] | [[images/260325/lm24_mass_filtered_contour/mass_residuals_cluver14_x_single.png]] |
| **260305 style - by z** | [[images/260325/lm24_mass_filtered/LM24_clipped_by_z.png]] | [[images/260325/lm24_mass_filtered_contour/LM24_clipped_by_z.png]] |
| **260305 style - 4-panel by redshift** | [[images/260325/lm24_mass_filtered/LM24_clipped_panel.png]] | [[images/260325/lm24_mass_filtered_contour/LM24_clipped_panel.png]] |
| **260305 style - 4-panel by mass** | [[images/260325/lm24_mass_filtered/LM24_clipped_by_mass.png]] | [[images/260325/lm24_mass_filtered_contour/LM24_clipped_by_mass.png]] |
| **260305 style - Cluver14 x-axis 4-panel** | [[images/260325/lm24_mass_filtered/Cluver14_clipped_panel.png]] | [[images/260325/lm24_mass_filtered_contour/Cluver14_clipped_panel.png]] |

---

## LM24 Mass - ODR

| Description | Scatter/Hist2D | Contours |
|-------------|----------------|----------|
| **Mass Residuals by Redshift - 4 panels** | [[images/260325/lm24_mass_filtered_odr/mass_residuals_zbins.png]] | [[images/260325/lm24_mass_filtered_odr_contour/mass_residuals_zbins.png]] |
| **Mass Residuals by Redshift - single panel** | [[images/260325/lm24_mass_filtered_odr/mass_residuals_single.png]] | [[images/260325/lm24_mass_filtered_odr_contour/mass_residuals_single.png]] |
| **Mass Diff - 4 panels, LM24 x-axis** | [[images/260325/lm24_mass_filtered_odr/mass_residuals_lm24_x_zbins.png]] | [[images/260325/lm24_mass_filtered_odr_contour/mass_residuals_lm24_x_zbins.png]] |
| **Mass Diff - single panel, LM24 x-axis** | [[images/260325/lm24_mass_filtered_odr/mass_residuals_lm24_x_single.png]] | [[images/260325/lm24_mass_filtered_odr_contour/mass_residuals_lm24_x_single.png]] |
| **Mass Diff - 4 panels, Cluver14 x-axis** | [[images/260325/lm24_mass_filtered_odr/mass_residuals_cluver14_x_zbins.png]] | [[images/260325/lm24_mass_filtered_odr_contour/mass_residuals_cluver14_x_zbins.png]] |
| **Mass Diff - single panel, Cluver14 x-axis** | [[images/260325/lm24_mass_filtered_odr/mass_residuals_cluver14_x_single.png]] | [[images/260325/lm24_mass_filtered_odr_contour/mass_residuals_cluver14_x_single.png]] |
| **260305 style - by z** | [[images/260325/lm24_mass_filtered_odr/LM24_clipped_by_z.png]] | [[images/260325/lm24_mass_filtered_odr_contour/LM24_clipped_by_z.png]] |
| **260305 style - 4-panel by redshift** | [[images/260325/lm24_mass_filtered_odr/LM24_clipped_panel.png]] | [[images/260325/lm24_mass_filtered_odr_contour/LM24_clipped_panel.png]] |
| **260305 style - 4-panel by mass** | [[images/260325/lm24_mass_filtered_odr/LM24_clipped_by_mass.png]] | [[images/260325/lm24_mass_filtered_odr_contour/LM24_clipped_by_mass.png]] |
| **260305 style - Cluver14 x-axis 4-panel** | [[images/260325/lm24_mass_filtered_odr/Cluver14_clipped_panel.png]] | [[images/260325/lm24_mass_filtered_odr_contour/Cluver14_clipped_panel.png]] |

---

## Joint Mass - OLS

| Description | Scatter/Hist2D | Contours |
|-------------|----------------|----------|
| **Mass Residuals by Redshift - 4 panels** | [[images/260325/joint_mass_filtered/mass_residuals_zbins.png]] | [[images/260325/joint_mass_filtered_contour/mass_residuals_zbins.png]] |
| **Mass Residuals by Redshift - single panel** | [[images/260325/joint_mass_filtered/mass_residuals_single.png]] | [[images/260325/joint_mass_filtered_contour/mass_residuals_single.png]] |
| **Mass Diff - 4 panels, Joint x-axis** | [[images/260325/joint_mass_filtered/mass_residuals_lm24_x_zbins.png]] | [[images/260325/joint_mass_filtered_contour/mass_residuals_lm24_x_zbins.png]] |
| **Mass Diff - single panel, Joint x-axis** | [[images/260325/joint_mass_filtered/mass_residuals_lm24_x_single.png]] | [[images/260325/joint_mass_filtered_contour/mass_residuals_lm24_x_single.png]] |
| **Mass Diff - 4 panels, Cluver14 x-axis** | [[images/260325/joint_mass_filtered/mass_residuals_cluver14_x_zbins.png]] | [[images/260325/joint_mass_filtered_contour/mass_residuals_cluver14_x_zbins.png]] |
| **Mass Diff - single panel, Cluver14 x-axis** | [[images/260325/joint_mass_filtered/mass_residuals_cluver14_x_single.png]] | [[images/260325/joint_mass_filtered_contour/mass_residuals_cluver14_x_single.png]] |
| **260305 style - by z** | [[images/260325/joint_mass_filtered/joint_mass_clipped_by_z.png]] | [[images/260325/joint_mass_filtered_contour/joint_mass_clipped_by_z.png]] |
| **260305 style - 4-panel by redshift** | [[images/260325/joint_mass_filtered/joint_mass_clipped_panel.png]] | [[images/260325/joint_mass_filtered_contour/joint_mass_clipped_panel.png]] |
| **260305 style - 4-panel by mass** | [[images/260325/joint_mass_filtered/joint_mass_clipped_by_mass.png]] | [[images/260325/joint_mass_filtered_contour/joint_mass_clipped_by_mass.png]] |
| **260305 style - Cluver14 x-axis 4-panel** | [[images/260325/joint_mass_filtered/Cluver14_clipped_panel.png]] | [[images/260325/joint_mass_filtered_contour/Cluver14_clipped_panel.png]] |

---

## Joint Mass - ODR

| Description | Scatter/Hist2D | Contours |
|-------------|----------------|----------|
| **Mass Residuals by Redshift - 4 panels** | [[images/260325/joint_mass_filtered_odr/mass_residuals_zbins.png]] | [[images/260325/joint_mass_filtered_odr_contour/mass_residuals_zbins.png]] |
| **Mass Residuals by Redshift - single panel** | [[images/260325/joint_mass_filtered_odr/mass_residuals_single.png]] | [[images/260325/joint_mass_filtered_odr_contour/mass_residuals_single.png]] |
| **Mass Diff - 4 panels, Joint x-axis** | [[images/260325/joint_mass_filtered_odr/mass_residuals_lm24_x_zbins.png]] | [[images/260325/joint_mass_filtered_odr_contour/mass_residuals_lm24_x_zbins.png]] |
| **Mass Diff - single panel, Joint x-axis** | [[images/260325/joint_mass_filtered_odr/mass_residuals_lm24_x_single.png]] | [[images/260325/joint_mass_filtered_odr_contour/mass_residuals_lm24_x_single.png]] |
| **Mass Diff - 4 panels, Cluver14 x-axis** | [[images/260325/joint_mass_filtered_odr/mass_residuals_cluver14_x_zbins.png]] | [[images/260325/joint_mass_filtered_odr_contour/mass_residuals_cluver14_x_zbins.png]] |
| **Mass Diff - single panel, Cluver14 x-axis** | [[images/260325/joint_mass_filtered_odr/mass_residuals_cluver14_x_single.png]] | [[images/260325/joint_mass_filtered_odr_contour/mass_residuals_cluver14_x_single.png]] |
| **260305 style - by z** | [[images/260325/joint_mass_filtered_odr/joint_mass_clipped_by_z.png]] | [[images/260325/joint_mass_filtered_odr_contour/joint_mass_clipped_by_z.png]] |
| **260305 style - 4-panel by redshift** | [[images/260325/joint_mass_filtered_odr/joint_mass_clipped_panel.png]] | [[images/260325/joint_mass_filtered_odr_contour/joint_mass_clipped_panel.png]] |
| **260305 style - 4-panel by mass** | [[images/260325/joint_mass_filtered_odr/joint_mass_clipped_by_mass.png]] | [[images/260325/joint_mass_filtered_odr_contour/joint_mass_clipped_by_mass.png]] |
| **260305 style - Cluver14 x-axis 4-panel** | [[images/260325/joint_mass_filtered_odr/Cluver14_clipped_panel.png]] | [[images/260325/joint_mass_filtered_odr_contour/Cluver14_clipped_panel.png]] |

---

## Summary

| Mass Type | Fit Method | Scatter/Hist2D | Contours |
|-----------|------------|----------------|----------|
| LM24 | OLS | `lm24_mass/` | `lm24_mass_filtered_contour/` |
| LM24 | ODR | `lm24_mass_filtered_odr/` | `lm24_mass_filtered_odr_contour/` |
| Joint | OLS | `joint_mass/` | `joint_mass_filtered_contour/` |
| Joint | ODR | `joint_mass_filtered_odr/` | `joint_mass_filtered_odr_contour/` |
