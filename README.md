# Objective

This project attempts to reproduce basic published properties
of the exoplanet KIC 6922244 from the star Kepler-8b using publicly available Kepler
photometric data. This is an independent practice project using real astronomical data and exoplanet light curves

The primary goals are to:

- recover the orbital period using Box-Least Squares (BLS)
- measure the transit depth
- estimate the planet-to-star radius ratio
- estimate the planet's radius
- compare the results with published values
- compare different quarters
- use BATMAN for fast calculation of the exoplanet transit

# Data

Kepler target: KIC 6922244

Mission: Kepler

Quarter: 4 (initially)

Cadence: Long cadence

Data source: MAST

The light curve was downloaded using the Python package Lightkurve.

# How to Reproduce 

```bash
git clone https://github.com/ekamgill1671/kepler-8b-transit-reproduction.git
cd kepler-8b-transit-reproduction
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook analysis/
```

Open the notebook in `analysis/` and run all cells. Figures are saved to `figures/`.
(Edit the notebook name above if it differs.)

# License

MIT. See [LICENSE](LICENSE).

# Methods

I used Kepler Quarter 4 long-cadence observations of KIC 6922244, the host star of Kepler-8b, and analyzed the data using Python and Lightkurve.

The analysis followed these steps:

1. Downloaded the long-cadence Kepler light curve with Lightkurve.
2. Removed missing values (NaNs), normalized the flux to a median of 1, and removed outliers more than 9σ from the median.
3. Ran a BLS periodogram to search for the repeating transit signal.
4. Took the orbital period and transit epoch (time of a reference mid-transit) at the highest BLS peak.
5. Flattened the light curve to remove slow brightness trends, testing window lengths of 101, 201, 401, and 801 data points.
6. Chose a window length of 401 points (~8 days at long cadence) as a compromise between removing slow trends and preserving the transit.
7. Folded the light curve on the BLS period and epoch so that every transit lines up at time 0.
8. Binned the folded light curve into 0.01-day (~14-minute) bins to reduce scatter.
9. Measured the median in-transit flux (F_in) and out-of-transit flux (F_out) and calculated the depth, δ = (F_out − F_in) / F_out.
10. Estimated Rp/R★ = √δ and multiplied by the published stellar radius to get the planet's radius.
11. Repeated the depth measurement for each of the 18 quarters and for all quarters stitched together.
12. Generated a limb-darkened transit model with batman using the published parameters.

# Results

Using a Box-Least Squares periodogram, I recovered an orbital period of approximately 3.520 days for KIC 6922244. This is close to the published orbital period of approximately 3.523 days.

Orbital period: BLS recovered a period of 3.520 days. The original period grid only tested values every 0.01 days, so it could not land on the true period. Refining the grid to 20,000 values between 3.4 and 3.6 days gave 3.5225 days, matching the published 3.52254 days.

Transit depth: With a 401-point flattening window, Quarter 4 gave F_in = 0.99182 and F_out = 1.00001, a depth of 0.819%.

Planet size: The depth gives Rp/R★ = √0.00819 ≈ 0.090, so the planet's radius is about 9% of its star's. Using the stellar radius of 1.486 R☉ from Jenkins et al. (2010) and 1 R☉ ≈ 9.731 R_J, the planet's radius is 1.308 R_J, about 7.8% smaller than the published 1.419 R_J.

Comparing quarters: At first, the depth varied by about 30% between quarters. The cause was mixed cadences: without specifying a cadence, some quarters downloaded 1-minute short-cadence data instead of 30-minute long-cadence data. The flattening window is counted in data points, so for short-cadence data 401 points cover only ~6.7 hours, which partly flattened away the ~3.3-hour transit. After forcing long cadence for every quarter, the depths agreed to within about 2% (0.857–0.873%).



# Figures 

![Kepler-8b Transit Quarter 4](./figures/LC_Kepler-8b_final.png)

**Figure 1.** Folded and binned light curve of Kepler-8b in a flattening window of 401 and a time bin size of 0.01. The transit is centered near orbital phase 0. The dashed lines indicate the median in-transit and out-of-transit fluxes used to calculate the transit depth. This light curve graph only represents quarter 4. 

![Kepler-8b Transit Combined Quarters](./figures/LC_Kepler-8b_combined_quarters.png)

**Figure 2.** Folded and binned light curve of Kepler-8b in a flattening window of 401 and a time bin size of 0.01. The transit is centered near orbital phase 0. The dashed lines indicate the median in-transit and out-of-transit fluxes used to calculate the transit depth. This light curve graph combines all 18 quarters.

 Folder | Shows |
| :--- | :--- |
| `LC_sigmavalues/` | Effect of different outlier (sigma) thresholds |
| `LC_periodograms/` | Lomb-Scargle vs. BLS periodograms |
| `LC_flattened_binned/` | Light curve before and after flattening and binning |
| `LC_diff_windowlengths/` | Transit with flattening windows of 101, 201, 401, and 801 points |
| `LC_diff_timebinsizes/` | Transit with bin sizes from 0.0001 to 1.0 days |
| `LC_diff_quarters/` | Each quarter before (`heavy_variations`) and after (`minimal_variations`) the cadence fix |
| `LC_BATMAN/` | Transits made using BATMAN package |


# Limitations

- Simplified radius relation: Rp/R★ = √δ assumes the star is equally bright across its disk. - Stars are dimmer near their edges (limb darkening), and Kepler-8b crosses near the edge of its star (impact parameter b ≈ 0.72), so it blocks less light than (Rp/R★)² predicts. This makes √δ underestimate the planet's size and likely explains most of the 7.8% difference.
- Flattening window: the measured depth depends on the window length (0.585% at 101 points vs. 0.860% at 801 points).
- Transit regions: The depth depends on how the in-transit and out-of-transit regions are defined.
- Long cadence: each 29.4-minute measurement averages over part of the transit, slightly rounding its shape.
- Stellar radius: the planet's radius is directly proportional to the adopted stellar radius, and published values differ between studies

# Data & acknowledgments

This project uses data and services from the NASA Exoplanet Archive, operated by the California Institute of Technology under contract with NASA's Exoplanet Exploration Program. Kepler data were obtained from the Mikulski Archive for Space Telescopes (MAST).

Jenkins, J. M., Borucki, W. J., Koch, D. G., et al. 2010, "Discovery and Rossiter-McLaughlin Effect of Exoplanet Kepler-8b," The Astrophysical Journal, 724, 1108. https://arxiv.org/abs/1001.0416

Kreidberg, L. 2015, "batman: BAsic Transit Model cAlculatioN in Python," Publications of the Astronomical Society of the Pacific, 127, 1161. https://arxiv.org/abs/1507.08285

Lightkurve Collaboration 2018, "Lightkurve: Kepler and TESS time series analysis in Python," Astrophysics Source Code Library, ascl:1812.013.

# Software

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- Lightkurve
- Astropy
