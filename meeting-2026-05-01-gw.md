# Context

## Summary

* I rebuilt the GSMF audit from scratch in `260501_work`, using only the fresh pipeline outputs from that directory.
* The most important correction relative to the first pass is that the catalog mass columns are **already** in `log10(M*/Msun)`.
	* In particular, `Mstar_cluver14_clipped`, `LM24_Cap13_Joint_Mstar`, and `LM24_Mass` should not be logged again.
	* This fixes the earlier failure mode where the GSMF plots had essentially no meaningful curves in the `logM=7-13` mass grid.
* I compute GSMFs for three mass definitions:
	* original Cluver14/WISE mass: `Mstar_cluver14_clipped`,
	* local ODR correction, fit at `0<z<0.1`,
	* global ODR correction, fit on every finite K-band comparison mass.
* The redshift bins are:
	* `0.0-0.1`,
	* `0.1-0.2`,
	* `0.2-0.3`,
	* `0.3-0.4`,
	* `0.4-zmax`, where `zmax=0.576144` in this catalog.
* The main GSMF estimator is now the 1/Vmax estimator with W1 limiting redshifts, and raw shell-volume counts are retained only as a diagnostic.
* The final outputs are in:
	* `work/260501_work/outputs/tables`
	* `work/260501_work/outputs/plots`
	* `work/260501_work/main.pdf`

## High-Level Takeaways

* The full parquet catalog has 19,603,967 rows; 19,599,374 have finite positive redshifts and finite W1-rest/mass information.
* The K-band comparison subset has 927,524 finite `LM24_Cap13_Joint_Mstar` entries.
* The local ODR fit uses 627,067 galaxies at `0<z<0.1`.
* The corrected GSMF plots now show visible 1/Vmax curves, uncertainty bars, completeness-limit markers, and the LM24 reference curve.
* The completeness limits increase with redshift as expected:
	* original-mass 95% limits go from `logM=9.59` in `z=0.0-0.1` to `logM=10.80` in `z=0.4-0.576`.
* I would still treat the "cell weighted" GSMF as diagnostic rather than final; the cleaner final candidate is the 1/Vmax GSMF with bins below the 95% mass-completeness limit flagged/excluded.

---

# Method

## Mass Definitions and ODR Correction

The original mass is the catalog column:

```python
logM_original = catalog["Mstar_cluver14_clipped"]
```

The K-band comparison mass is:

```python
logM_K = catalog["LM24_Cap13_Joint_Mstar"]
```

Both are already `log10(M*/Msun)`. The ODR correction is fit as:

```python
logM_K = a * logM_WISE + b
logM_WISE_corr = a * logM_WISE + b
```

Equivalently,

$$
\log_{10} M_{\star,K} = a \log_{10}M_{\star,\mathrm{WISE}} + b
$$

and

$$
\log_{10} M_{\star,\mathrm{corr}} =
a \log_{10}M_{\star,\mathrm{WISE}} + b .
$$

|Fit|N|Slope `a`|Intercept `b`|Median residual|Residual std.|Raw median offset|
|---|---:|---:|---:|---:|---:|---:|
|Local, `0<z<0.1`|627,067|1.0228|0.1062|-0.0237|0.2208|0.3297|
|Global, all finite K masses|927,524|1.1369|-1.0791|-0.0238|0.2354|0.3926|

|ODR Fits|Residuals|
|---|---|
|[[images/260501/mass_calibration_odr.png]]|[[images/260501/mass_calibration_residuals.png]]|

## 1/Vmax GSMF

For every galaxy, I compute the largest redshift at which the object would still satisfy the W1 flux limit.

When `W1_abs_rest` is finite:

$$
W1_{\lim} = M_{W1,\mathrm{rest}} + DM(z_{\lim}) .
$$

For fallback rows, I use luminosity-distance scaling from the observed W1:

$$
D_L(z_{\lim}) = D_L(z_{\mathrm{obs}})\,10^{0.2(W1_{\lim}-W1_{\mathrm{obs}})} .
$$

For each redshift shell:

$$
V_{\max,\mathrm{eff}} =
f_{\mathrm{sky}}
\left[
V_c\left(\min(z_{\lim},z_{\mathrm{hi}})\right) -
V_c(z_{\mathrm{lo}})
\right] .
$$

The binned GSMF is:

$$
\Phi(M_j) =
\frac{1}{\Delta\log M}
\sum_{i\in j}
\frac{1}{V_{\max,\mathrm{eff},i}} .
$$

The plotted uncertainty is the quadrature sum of the 1/Vmax weights:

$$
\sigma_\Phi =
\frac{1}{\Delta\log M}
\left(\sum_i V_{\max,\mathrm{eff},i}^{-2}\right)^{1/2}.
$$

## Completeness

For the Pozzetti-style completeness estimate, each galaxy is assigned the mass it would have if observed at the W1 limit:

$$
\log M_{\lim} = \log M + 0.4(W1 - W1_{\lim}) .
$$

Inside each redshift bin:

1. Sort/select by W1.
2. Keep the faintest 20%.
3. Use the 95th percentile of the corresponding `logM_lim` values as the main mass-completeness threshold.
4. Also record the 50%, 80%, and 90% thresholds.

For the original mass definition, the thresholds are:

|z bin|N|W1 faint cut|50%|80%|90%|95%|
|---|---:|---:|---:|---:|---:|---:|
|0.0-0.1|2,844,882|16.041|9.009|9.361|9.500|9.593|
|0.1-0.2|7,549,001|16.152|9.759|10.036|10.162|10.253|
|0.2-0.3|7,405,831|15.861|9.888|10.187|10.342|10.453|
|0.3-0.4|1,671,135|15.318|10.359|10.569|10.664|10.731|
|0.4-0.576|128,525|14.840|10.625|10.720|10.769|10.803|

## LM24 Reference Curve

All GSMF plots include the same LM24 reference curve:

```python
def _lm24_curve(logm):
    log_phi1 = -4.85
    log_phi2 = -2.85
    logMs = 11.33
    alpha1 = 0.92
    alpha2 = -1.38
    M = 10 ** logm
    Ms = 10 ** logMs
    phi1 = 10 ** log_phi1
    phi2 = 10 ** log_phi2
    return ((phi1 * (M / Ms) ** alpha1 + phi2 * (M / Ms) ** alpha2)
            * np.exp(-M / Ms) / Ms) * (M * np.log(10))
```

---

# Results

## M-z Completeness Diagnostics

These are the main sanity-check plots for whether the mass-completeness boundary is behaving sensibly in mass-redshift space.

|Mass Definition|M-z Occupancy|Completeness Limit Summary|Cell Completeness|Mass Histograms|
|---|---|---|---|---|
|Original|[[images/260501/mass_redshift_original.png]]|[[images/260501/completeness_limits_overlay_mz_original.png]]|[[images/260501/completeness_heatmap_original.png]]|[[images/260501/mstar_histograms_with_masslimit_lines_panels_original.png]]|
|Local ODR|[[images/260501/mass_redshift_local_odr.png]]|[[images/260501/completeness_limits_overlay_mz_local_odr.png]]|[[images/260501/completeness_heatmap_local_odr.png]]|[[images/260501/mstar_histograms_with_masslimit_lines_panels_local_odr.png]]|
|Global ODR|[[images/260501/mass_redshift_global_odr.png]]|[[images/260501/completeness_limits_overlay_mz_global_odr.png]]|[[images/260501/completeness_heatmap_global_odr.png]]|[[images/260501/mstar_histograms_with_masslimit_lines_panels_global_odr.png]]|

## Combined 1/Vmax GSMFs

Each plot below overlays all redshift bins for one mass definition. Points are 1/Vmax densities with quadrature weight errors. Vertical colored lines mark the 95% Pozzetti mass limit for each redshift bin. The black dashed line is LM24.

|Original|Local ODR|Global ODR|
|---|---|---|
|[[images/260501/gsmf_combined_original.png]]|[[images/260501/gsmf_combined_local_odr.png]]|[[images/260501/gsmf_combined_global_odr.png]]|

## Comparing Mass Definitions by Redshift

These panels compare original, local-ODR, and global-ODR masses within each redshift bin.

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|
|---|---|---|
|[[images/260501/gsmf_mass_definition_compare_z_0.0_0.1.png]]|[[images/260501/gsmf_mass_definition_compare_z_0.1_0.2.png]]|[[images/260501/gsmf_mass_definition_compare_z_0.2_0.3.png]]|

|z=0.3-0.4|z=0.4-0.576|
|---|---|
|[[images/260501/gsmf_mass_definition_compare_z_0.3_0.4.png]]|[[images/260501/gsmf_mass_definition_compare_z_0.4_0.576.png]]|

## Estimator Comparisons

These are the most useful plots for deciding which correction is actually driving the GSMF shape. Each panel compares:

* raw shell-volume counts,
* 1/Vmax,
* 1/Vmax with bins below the 95% mass limit removed,
* 1/Vmax divided by empirical cell completeness.

### Original Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|
|---|---|---|
|[[images/260501/gsmf_variants_original_z_0.0_0.1.png]]|[[images/260501/gsmf_variants_original_z_0.1_0.2.png]]|[[images/260501/gsmf_variants_original_z_0.2_0.3.png]]|

|z=0.3-0.4|z=0.4-0.576|
|---|---|
|[[images/260501/gsmf_variants_original_z_0.3_0.4.png]]|[[images/260501/gsmf_variants_original_z_0.4_0.576.png]]|

### Local ODR Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|
|---|---|---|
|[[images/260501/gsmf_variants_local_odr_z_0.0_0.1.png]]|[[images/260501/gsmf_variants_local_odr_z_0.1_0.2.png]]|[[images/260501/gsmf_variants_local_odr_z_0.2_0.3.png]]|

|z=0.3-0.4|z=0.4-0.576|
|---|---|
|[[images/260501/gsmf_variants_local_odr_z_0.3_0.4.png]]|[[images/260501/gsmf_variants_local_odr_z_0.4_0.576.png]]|

### Global ODR Masses

|z=0.0-0.1|z=0.1-0.2|z=0.2-0.3|
|---|---|---|
|[[images/260501/gsmf_variants_global_odr_z_0.0_0.1.png]]|[[images/260501/gsmf_variants_global_odr_z_0.1_0.2.png]]|[[images/260501/gsmf_variants_global_odr_z_0.2_0.3.png]]|

|z=0.3-0.4|z=0.4-0.576|
|---|---|
|[[images/260501/gsmf_variants_global_odr_z_0.3_0.4.png]]|[[images/260501/gsmf_variants_global_odr_z_0.4_0.576.png]]|

---

# Table Diagnostics

## GSMF Bin Counts

These are counts inside the `logM=7-13` GSMF mass grid.

|Mass definition|z bin|N in mass grid|Positive 1/Vmax bins|Complete bins|
|---|---:|---:|---:|---:|
|Original|0.0-0.1|2,841,073|54|34|
|Original|0.1-0.2|7,549,001|36|27|
|Original|0.2-0.3|7,405,831|28|25|
|Original|0.3-0.4|1,671,134|24|23|
|Original|0.4-0.576|128,525|19|22|
|Local ODR|0.0-0.1|2,842,245|58|31|
|Local ODR|0.1-0.2|7,549,001|37|24|
|Local ODR|0.2-0.3|7,405,831|29|22|
|Local ODR|0.3-0.4|1,671,134|24|19|
|Local ODR|0.4-0.576|128,525|19|18|
|Global ODR|0.0-0.1|2,840,360|59|31|
|Global ODR|0.1-0.2|7,548,998|39|24|
|Global ODR|0.2-0.3|7,405,830|30|21|
|Global ODR|0.3-0.4|1,671,133|26|18|
|Global ODR|0.4-0.576|128,525|21|17|

## Validation

* Full catalog row count matches parquet metadata: `19,603,967`.
* K-band calibration subset is `927,524`, consistent with the expected ~927k scale.
* The final GSMF tables have no negative densities.
* The plots were visually checked after fixing the log-mass handling issue.
* The full research-style report compiles at:
	* `work/260501_work/main.pdf`

## Caveats / Next Things to Decide

* The `0.4-zmax` bin is real but should probably be interpreted as a high-redshift diagnostic tail rather than the same kind of clean shell as the lower bins.
* The empirical cell-completeness-weighted GSMF can strongly amplify incomplete bins. I would use it as a diagnostic, not as the headline final GSMF.
* The mass-cut 1/Vmax result is cleaner: keep 1/Vmax, visually mark/exclude bins below the 95% mass limit, and compare original/local/global mass definitions.
* The local ODR correction is probably more physically defensible if the K-band calibration is meant to anchor the low-redshift mass scale; the global correction is still useful for bounding the systematic.

---

# Cross-Check Against the 260424 Pipeline

After the fresh `260501_work` run, I compared the saved scripts, tables, and diagnostics against the earlier `260424_work` outputs. The point of this check was to understand why the new GSMFs can look visually different even when the catalog and broad selection are nominally the same.

## Summary of the Difference

The main discrepancy is not a different input sample. In the overlapping redshift bins, the original-mass GSMF has identical object counts:

|z bin|Current `260501` N|Old `260424` N|
|---|---:|---:|
|0.0-0.1|2,841,073|2,841,073|
|0.1-0.2|7,549,001|7,549,001|
|0.2-0.3|7,405,831|7,405,831|
|0.3-0.4|1,671,134|1,671,134|

The large visual differences mostly come from bins below the 95% mass-completeness limit, where the 1/Vmax weights are most sensitive to the limiting-redshift prescription.

The old pipeline computed the W1 limiting redshift by observed-magnitude luminosity-distance scaling:

$$
D_{L,\max} =
D_L(z_{\rm obs})\,10^{0.2(W1_{\lim}-W1_{\rm obs})}.
$$

The current pipeline instead prefers the catalog rest-frame W1 absolute magnitude:

$$
W1_{\lim} = M_{W1,\rm rest} + DM(z_{\lim}).
$$

The corresponding effective volume in a redshift shell is:

$$
V_{\max,\rm eff} =
f_{\rm sky}
\left[
V_c\left(\min(z_{\lim},z_{\rm hi})\right)
- V_c(z_{\rm lo})
\right].
$$

Using `W1_abs_rest` usually gives a smaller limiting redshift than the old observed-W1 scaling, especially for faint/low-mass objects near the flux limit. Smaller `z_{\lim}` means smaller `Vmax`, and therefore larger 1/Vmax density estimates:

$$
\Phi_j =
\frac{1}{\Delta\log M}
\sum_{i\in j}
\frac{1}{V_{\max,\rm eff,i}}.
$$

That is why the new curves can rise relative to the old curves in the incomplete low-mass regime, while agreeing well in the mass-complete regime.

## Direct GSMF Overlays

The plots below overlay the old `260424` 1/Vmax GSMFs against the current `260501` 1/Vmax GSMFs. The gray squares are the old observed-W1-scaling Vmax result. The colored circles are the current W1-rest-based Vmax result. Faint colored points are below the current 95% mass-completeness limit.

|Original masses|Local ODR masses|Global ODR masses|
|---|---|---|
|[[images/260501/compare_260424_gsmf_overlay_original.png]]|[[images/260501/compare_260424_gsmf_overlay_local_odr.png]]|[[images/260501/compare_260424_gsmf_overlay_global_odr.png]]|

The original and global-ODR comparisons are the cleanest because the mass definitions are effectively the same between runs. The local-ODR comparison is less direct, because the definition of the local calibration sample changed:

|Fit|260424 definition|260501 definition|
|---|---|---|
|Local ODR|`z<0.05`, 167,021 calibrators|`0<z<0.1`, 627,067 calibrators|
|Global ODR|all finite K-band masses, 927,524 calibrators|all finite K-band masses, 927,524 calibrators|

## Bin-by-Bin Ratios

These ratio panels show the same point more explicitly. The ratio is:

$$
R(M,z) =
\frac{\Phi_{\rm 260501}(M,z)}
     {\Phi_{\rm 260424}(M,z)}.
$$

Points below the 95% mass-completeness threshold are faded. In the original and global-ODR cases, the complete bins are essentially at unity; the large ratios are concentrated in low-mass incomplete bins.

|Original masses|Local ODR masses|Global ODR masses|
|---|---|---|
|[[images/260501/compare_260424_gsmf_ratio_original.png]]|[[images/260501/compare_260424_gsmf_ratio_local_odr.png]]|[[images/260501/compare_260424_gsmf_ratio_global_odr.png]]|

For the original-mass GSMF, the median current/old 1/Vmax ratios are:

|z bin|Median ratio, all positive bins|Median ratio, complete bins|
|---|---:|---:|
|0.0-0.1|1.020|1.000|
|0.1-0.2|1.000|1.000|
|0.2-0.3|1.038|1.000|
|0.3-0.4|1.008|1.000|

For the global-ODR GSMF, the same comparison is also close to unity in the complete regime:

|z bin|Median ratio, all positive bins|Median ratio, complete bins|
|---|---:|---:|
|0.0-0.1|1.021|1.000|
|0.1-0.2|1.003|1.000|
|0.2-0.3|1.046|1.000|
|0.3-0.4|1.009|1.000|

The local-ODR ratios are larger because the calibration sample changed from `z<0.05` to `0<z<0.1`, which changes the fitted mass correction itself. That is a definitional change, not a direct Vmax failure.

## Completeness Curves and ODR Parameters

The broad Pozzetti 95% limits agree exactly for the original mass definition in the overlapping bins. This is important: the mass-completeness calculation itself is not driving the discrepancy.

|Completeness thresholds|ODR calibration parameters|
|---|---|
|[[images/260501/compare_260424_completeness_threshold_comparison.png]]|[[images/260501/compare_260424_odr_parameter_comparison.png]]|

The global ODR fit is essentially unchanged:

|Fit|Slope|Intercept|N|
|---|---:|---:|---:|
|260424 global|1.136891|-1.079176|927,524|
|260501 global|1.136882|-1.079069|927,524|

The local fit changed because the redshift range changed:

|Fit|Slope|Intercept|N|
|---|---:|---:|---:|
|260424 local, `z<0.05`|1.051454|-0.250558|167,021|
|260501 local, `0<z<0.1`|1.022827|0.106173|627,067|

## Trust Assessment

For the headline GSMF, I would use the current `260501_work` result, but only interpret the bins above the 95% Pozzetti mass-completeness limit. In that regime, the current and old results agree closely for the original and global-ODR masses, and the current run uses the intended `W1_abs_rest` limiting-redshift calculation.

For completeness-weighted diagnostic curves, I would still treat the old `260424_work` machinery as more mature. It contains more physically motivated cell-completeness and forward-model diagnostics. The current empirical cell-completeness correction is useful for stress-testing, but I would not make it the headline curve without porting the older completeness-grid logic into the new pipeline.

The practical interpretation is therefore:

* The apparent GSMF disagreement is mostly a low-mass/incomplete-bin effect.
* The mass-complete original/global-ODR bins are stable across the two runs.
* The local-ODR comparison differs partly because "local" changed from `z<0.05` to `0<z<0.1`.
* The high-redshift `0.4-zmax` bin in the new run has no direct `260424` counterpart and should remain a diagnostic tail unless explicitly promoted.

The most useful next pipeline improvement would be to keep the current W1-rest-based Vmax calculation, but add an old-style observed-W1 Vmax sensitivity curve and port the `260424` cell-completeness / forward-model completeness diagnostics into `260501_work`.

