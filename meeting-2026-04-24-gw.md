# Context

* Diagnostic notes for the WISExSuperCOSMOS + 2MPZ merged catalog GSMF/completeness work.
* The goal here is to compare several levels of correction:
	* raw volume-count GSMFs,
	* 1/Vmax GSMFs,
	* 1/Vmax plus a scalar survey-completeness correction,
	* 1/Vmax plus a Pozzetti-style mass-completeness correction,
	* 1/Vmax plus a local forward-model completeness correction.
* I also compare the baseline Cluver14 WISE stellar masses to two ODR-corrected versions that approximately snap the WISE masses onto the joint K-band mass scale.

## How the GSMF is Computed

1. Start from the merged catalog and use `zPhoto_Corr`, `W1`, and a chosen stellar-mass column.
2. Split the catalog into redshift bins: 0.0-0.1, 0.1-0.2, 0.2-0.3, and 0.3-0.4.
3. Bin galaxies in stellar mass using 0.1 dex bins over log(M*/Msun)=7-13.
4. For the raw GSMF, compute number density as `N / (V_shell * dlogM)` using a flat LCDM cosmology with H0=70 and Om0=0.3.
5. For 1/Vmax, estimate the maximum redshift at which each galaxy would still pass the W1<17 selection using luminosity-distance scaling:
	* `D_L,max = D_L(z) * 10 ** (0.2 * (W1_limit - W1_obs))`.
6. Clip each galaxy's accessible volume to the current redshift shell and sum `1/Vmax_eff` in each mass bin.
7. All GSMF plots include the LM24 curve as a visual reference.

## Completeness Methods

### 1. Scalar Survey Completeness

* This is the simplest comparison case.
* The WISExSuperCOSMOS paper quotes an approximate high-latitude catalog completeness of 90%.
* The correction is just `phi = phi_1/Vmax / 0.90`.
* This is useful as a reference but is not a true mass/redshift-dependent selection function.

### 2. Pozzetti-Style Mass Completeness

* For every galaxy, estimate the stellar mass it would have if observed at the W1 flux limit:
	* `logM_lim = logM + 0.4 * (W1_obs - W1_limit)`.
* In each redshift bin, use the faintest 20% of galaxies in W1.
* The main threshold is the 95th percentile of these `logM_lim` values.
* For cell-by-cell completeness, compute the fraction of faint-end `logM_lim` values below each mass-bin center.
* The GSMF correction is `phi = phi_1/Vmax / C_pozzetti(M,z)`, with a floor of 5% to avoid infinite corrections.

### 3. Local Forward-Model Completeness

* Select a local reference set with z<0.05.
* Infer each local galaxy's absolute W1 from its observed W1 and luminosity distance.
* Reobserve each local galaxy at the midpoint of each redshift bin.
* A reobserved galaxy is recovered if its shifted apparent W1 remains brighter than W1=17.
* In each mass/redshift cell, compute the recovered fraction.
* The GSMF correction is `phi = phi_1/Vmax / C_forward(M,z)`, again with a 5% floor.
* This is intentionally simple and diagnostic. It does not yet model B/R cuts, angular mask structure, K-correction evolution, or population evolution.

### 4. Fine-Grid Completeness Diagnostics

* In addition to the broad GSMF redshift bins, I made 20 x 20 completeness heatmaps over the same M-z range.
* These are intended to show where the completeness boundary moves continuously in the M-z plane.

## ODR Mass Calibration

* The fitted relation is `joint_K_mass = slope * Mstar_cluver14_clipped + intercept`.
* The corrected mass is then defined by applying this fitted line to the WISE/Cluver14 mass.
* The global fit uses all galaxies with finite joint K-band masses.
* The local fit uses only the z<0.05 subset with finite joint K-band masses.

|No Correction / Fit Input|Global ODR-Corrected|Local ODR-Corrected|
|---|---|---|
|[[images/260424/mass_calibration_wise_vs_joint_odr_fits.png]]|[[images/260424/mass_calibration_corrected_vs_joint_global_odr.png]]|[[images/260424/mass_calibration_corrected_vs_joint_local_odr.png]]|

## Completeness Diagnostics

### Original Cluver14 Masses

|Limit Overlay|Pozzetti Heatmap|Forward Heatmap|
|---|---|---|
|[[images/260424/original_completeness_limits_overlay_mz.png]]|[[images/260424/original_completeness_heatmap_mass_selection_completeness.png]]|[[images/260424/original_completeness_heatmap_forward_model_local_reobserve.png]]|

|Fine Pozzetti Grid|Fine Forward Grid|Accessible Volume Fraction|
|---|---|---|
|[[images/260424/original_fine_grid_completeness_heatmap_mass_selection_completeness.png]]|[[images/260424/original_fine_grid_completeness_heatmap_forward_model_local_reobserve.png]]|[[images/260424/original_completeness_heatmap_vmax_volume_access_fraction.png]]|

### Global ODR-Corrected Masses

|Limit Overlay|Pozzetti Heatmap|Forward Heatmap|
|---|---|---|
|[[images/260424/global_odr_completeness_limits_overlay_mz.png]]|[[images/260424/global_odr_completeness_heatmap_mass_selection_completeness.png]]|[[images/260424/global_odr_completeness_heatmap_forward_model_local_reobserve.png]]|

|Fine Pozzetti Grid|Fine Forward Grid|Accessible Volume Fraction|
|---|---|---|
|[[images/260424/global_odr_fine_grid_completeness_heatmap_mass_selection_completeness.png]]|[[images/260424/global_odr_fine_grid_completeness_heatmap_forward_model_local_reobserve.png]]|[[images/260424/global_odr_completeness_heatmap_vmax_volume_access_fraction.png]]|

### Local ODR-Corrected Masses

|Limit Overlay|Pozzetti Heatmap|Forward Heatmap|
|---|---|---|
|[[images/260424/local_odr_completeness_limits_overlay_mz.png]]|[[images/260424/local_odr_completeness_heatmap_mass_selection_completeness.png]]|[[images/260424/local_odr_completeness_heatmap_forward_model_local_reobserve.png]]|

|Fine Pozzetti Grid|Fine Forward Grid|Accessible Volume Fraction|
|---|---|---|
|[[images/260424/local_odr_fine_grid_completeness_heatmap_mass_selection_completeness.png]]|[[images/260424/local_odr_fine_grid_completeness_heatmap_forward_model_local_reobserve.png]]|[[images/260424/local_odr_completeness_heatmap_vmax_volume_access_fraction.png]]|

## Forward-Model Diagnostics

### Original Cluver14 Masses

|Input Reference Diagnostics|Reobserved W1 vs Real W1|Recovered Fraction by Mass|
|---|---|---|
|[[images/260424/original_forward_model_input_diagnostics.png]]|[[images/260424/original_forward_model_reobserved_w1_by_redshift.png]]|[[images/260424/original_forward_model_recovery_fraction_by_mass.png]]|

### Global ODR-Corrected Masses

|Input Reference Diagnostics|Reobserved W1 vs Real W1|Recovered Fraction by Mass|
|---|---|---|
|[[images/260424/global_odr_forward_model_input_diagnostics.png]]|[[images/260424/global_odr_forward_model_reobserved_w1_by_redshift.png]]|[[images/260424/global_odr_forward_model_recovery_fraction_by_mass.png]]|

### Local ODR-Corrected Masses

|Input Reference Diagnostics|Reobserved W1 vs Real W1|Recovered Fraction by Mass|
|---|---|---|
|[[images/260424/local_odr_forward_model_input_diagnostics.png]]|[[images/260424/local_odr_forward_model_reobserved_w1_by_redshift.png]]|[[images/260424/local_odr_forward_model_recovery_fraction_by_mass.png]]|

## Combined GSMFs Across Redshift Bins

### Original Cluver14 Masses

|Raw|1/Vmax|1/Vmax + scalar completeness|
|---|---|---|
|[[images/260424/original_gsmf_all_bins_raw_volume_uncorrected.png]]|[[images/260424/original_gsmf_all_bins_vmax_only.png]]|[[images/260424/original_gsmf_all_bins_vmax_plus_survey_completeness.png]]|

|1/Vmax + Pozzetti|1/Vmax + Forward Model|
|---|---|
|[[images/260424/original_gsmf_all_bins_vmax_plus_pozzetti_cell.png]]|[[images/260424/original_gsmf_all_bins_vmax_plus_forward_model.png]]|

### Global ODR-Corrected Masses

|Raw|1/Vmax|1/Vmax + scalar completeness|
|---|---|---|
|[[images/260424/global_odr_gsmf_all_bins_raw_volume_uncorrected.png]]|[[images/260424/global_odr_gsmf_all_bins_vmax_only.png]]|[[images/260424/global_odr_gsmf_all_bins_vmax_plus_survey_completeness.png]]|

|1/Vmax + Pozzetti|1/Vmax + Forward Model|
|---|---|
|[[images/260424/global_odr_gsmf_all_bins_vmax_plus_pozzetti_cell.png]]|[[images/260424/global_odr_gsmf_all_bins_vmax_plus_forward_model.png]]|

### Local ODR-Corrected Masses

|Raw|1/Vmax|1/Vmax + scalar completeness|
|---|---|---|
|[[images/260424/local_odr_gsmf_all_bins_raw_volume_uncorrected.png]]|[[images/260424/local_odr_gsmf_all_bins_vmax_only.png]]|[[images/260424/local_odr_gsmf_all_bins_vmax_plus_survey_completeness.png]]|

|1/Vmax + Pozzetti|1/Vmax + Forward Model|
|---|---|
|[[images/260424/local_odr_gsmf_all_bins_vmax_plus_pozzetti_cell.png]]|[[images/260424/local_odr_gsmf_all_bins_vmax_plus_forward_model.png]]|

## Per-Redshift GSMF Method Comparisons

### Original Cluver14 Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|z=0.3-0.4|
|---|---|---|---|
|[[images/260424/original_gsmf_methods_comparison_z0.00_0.10.png]]|[[images/260424/original_gsmf_methods_comparison_z0.10_0.20.png]]|[[images/260424/original_gsmf_methods_comparison_z0.20_0.30.png]]|[[images/260424/original_gsmf_methods_comparison_z0.30_0.40.png]]|

### Global ODR-Corrected Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|z=0.3-0.4|
|---|---|---|---|
|[[images/260424/global_odr_gsmf_methods_comparison_z0.00_0.10.png]]|[[images/260424/global_odr_gsmf_methods_comparison_z0.10_0.20.png]]|[[images/260424/global_odr_gsmf_methods_comparison_z0.20_0.30.png]]|[[images/260424/global_odr_gsmf_methods_comparison_z0.30_0.40.png]]|

### Local ODR-Corrected Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|z=0.3-0.4|
|---|---|---|---|
|[[images/260424/local_odr_gsmf_methods_comparison_z0.00_0.10.png]]|[[images/260424/local_odr_gsmf_methods_comparison_z0.10_0.20.png]]|[[images/260424/local_odr_gsmf_methods_comparison_z0.20_0.30.png]]|[[images/260424/local_odr_gsmf_methods_comparison_z0.30_0.40.png]]|

## Mass Histograms

### Original Cluver14 Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|z=0.3-0.4|
|---|---|---|---|
|[[images/260424/original_mass_hist_z0.00_0.10.png]]|[[images/260424/original_mass_hist_z0.10_0.20.png]]|[[images/260424/original_mass_hist_z0.20_0.30.png]]|[[images/260424/original_mass_hist_z0.30_0.40.png]]|

### Global ODR-Corrected Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|z=0.3-0.4|
|---|---|---|---|
|[[images/260424/global_odr_mass_hist_z0.00_0.10.png]]|[[images/260424/global_odr_mass_hist_z0.10_0.20.png]]|[[images/260424/global_odr_mass_hist_z0.20_0.30.png]]|[[images/260424/global_odr_mass_hist_z0.30_0.40.png]]|

### Local ODR-Corrected Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|z=0.3-0.4|
|---|---|---|---|
|[[images/260424/local_odr_mass_hist_z0.00_0.10.png]]|[[images/260424/local_odr_mass_hist_z0.10_0.20.png]]|[[images/260424/local_odr_mass_hist_z0.20_0.30.png]]|[[images/260424/local_odr_mass_hist_z0.30_0.40.png]]|

## Notes To Fill In

* Add interpretation of which completeness estimate is most defensible for the paper.
* Check whether the local forward model is overly conservative at z>0.2.
* Decide whether to use original, global ODR, or local ODR mass scale as the main result.
* If possible, improve the selection function with B/R photometry or an explicit WISExSCOS/2MPZ mask/source-origin column.
