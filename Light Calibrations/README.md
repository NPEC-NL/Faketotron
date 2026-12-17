# Light calibration files

Faketotron uses one reference CSV per LED channel. The files in this directory
are the current calibrations. Check the lights with a PSI SpectraPen at least
once a year. Keep the previous files in a dated archive before replacing them.

## Helios Growth Room

The current Helios files use measurements taken on 16 December 2026.
The [2025 archive](archive/2025/) contains the three original reference files.
The following procedure applies to Helios only. The Daylight files are unchanged.

### Measurements and column order

Measure each channel separately at the lower left (`lowleft.csv`), centre
(`mid.csv`) and upper right (`topright.csv`). Each position has one SpectraPen
export. Despite the CSV extension, the instrument uses tabs. Skip the first
seven lines, including the `[nm]` line. The first field is wavelength in nm.
The table gives the one-based Measurement numbers, excluding wavelength.

| Channel | 25% | 50% | 75% | 100% | Reference file |
| --- | ---: | ---: | ---: | ---: | --- |
| Cool white (CW) | 1 | 2 | 3 | 4 | [HeliosCW.csv](HeliosCW.csv) |
| Deep red (DR) | 5 | 6 | 7 | 8 | [HeliosDR.csv](HeliosDR.csv) |
| Far red (FR) | 9 | 10 | 11 | 12 | [HeliosFR.csv](HeliosFR.csv) |

Parse the values as numbers, including scientific notation. Keep wavelengths
from 315 to 800 nm inclusive and sort them in ascending order. Verify that all
three files have the same 225 distinct wavelengths (315.7–799.9 nm in 2026)
and 12 finite readings per wavelength. Check the channel order against the
observed peaks near 450, 657 and 728 nm respectively.

### Spatial weighting and spectral fit

For each wavelength, channel and setting, calculate the weighted mean spectral
photon flux density in µmol m⁻² s⁻¹ nm⁻¹.

```text
mean = (lower_left + 2 × centre + upper_right) / 4
```

In 2025 the centre (point 5 of a 3 × 3 grid) had weight 0.20 and each of the
other eight positions had weight 0.10. The five settings were 20%, 40%, 60%,
80% and 100%. The 2026 weights of 0.25, 0.50 and 0.25 preserve the centre's
double weight relative to each corner. Its share of the total increased from
20% to 50%. Differences between the two calibrations therefore include the
effect of sampling different positions and cannot isolate LED ageing.

At each wavelength, fit `mean = A × x + b` by ordinary least squares with a
free intercept. Give the four settings equal weight and use `x = 25, 50, 75, 100`
in percentage points. Values below 25% are extrapolations. In particular,
the intercept is not a measurement with the lights off.

Write one comma-separated file per channel with the header `wavelength_nm,A,b`
and one row per wavelength. Keep full precision in the reference files.

### Light Tools coefficients

For each channel, integrate the fitted slopes and intercepts separately over
the band below. Use the trapezoidal rule with the actual wavelength spacing.
Include only samples inside the band, without adding interpolated endpoints.
This gives the same line as integrating the four weighted spectra first and
then fitting their integrals. The band flux is `A × x + b` in µmol m⁻² s⁻¹.

| Channel | Band (nm) | Sample limits (nm) | A | b | Band fit R² |
| --- | --- | --- | ---: | ---: | ---: |
| CW | 400–700 | 400.3–698.8 | 4.905616904 | 9.639416833 | 0.999769 |
| DR | 650–670 | 650.0–670.0 | 0.415334446 | 1.038229458 | 0.997161 |
| FR | 720–750 | 720.9–748.8 | 0.730628440 | 2.382387151 | 0.999576 |

R² describes the fit to the four integrated measurements in each band.
It can differ from the R² at individual wavelengths. The DR and FR bands
are specific to the Helios presets and differ from the R:FR integration bands.

Keep the Helios Growth Room coefficients in
[LightTools.tsx](../V2/workspace/web/src/ui/LightTools.tsx) and the standalone
HTML in sync with the reference files. Loading a spectral CSV alone does not
update the built-in coefficients.

### Comparison with 2025

Evaluate both years' fitted band fluxes at the same setting. The relative
change is `100 × (flux_2026 − flux_2025) / flux_2025`. These are model
comparisons, since the measurement settings differed between years.

| Channel | 25% | 50% | 75% | 100% |
| --- | ---: | ---: | ---: | ---: |
| CW | −6.05% | −6.13% | −6.15% | −6.17% |
| DR | −1.09% | −4.33% | −5.43% | −5.99% |
| FR | −2.98% | −3.37% | −3.51% | −3.58% |
