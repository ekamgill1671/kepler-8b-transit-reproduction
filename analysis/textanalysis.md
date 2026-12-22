# Analysis

## Introduction

I analyzed KIC 6922244 (also called Kepler-8), a star in the constellation Lyra about 3,300 light-years from Earth. It hosts Kepler-8b, a hot Jupiter that transits (passes in front of) the star every 3.5 days. I used Kepler observations of this star to detect and measure those transits.

## Initial Light Curve

To begin, I downloaded the star's light curve (its brightness over time), removed NaN ("not a number") values, and normalized it. Normalizing divides every flux value by the median flux, so the typical brightness equals 1.0. This makes transits and other variations easier to read as fractions of the star's normal brightness, instead of as large raw numbers.

Next, I used the `remove_outliers()` function to remove points caused by things like telemetry glitches and cosmic rays. The parameter `sigma` sets how many standard deviations a point's flux can be from the median before it counts as an outlier and is removed.

To choose sigma, I looked at the initial light curve. The main band of data spanned about 0.998 to 1.002, so the standard deviation (σ) is roughly 0.001. There were also upward spikes reaching 1.010–1.012. A spike at 1.010 is 0.010 above the median of 1.000, which is 0.010 / 0.001 = 10σ. I chose sigma = 8–9 because it sits just below those spikes, so they are removed, but well above the normal scatter. Going much lower starts removing real data. With a low value like sigma = 3, Lightkurve treats points in the transit dip as outliers and deletes them, which can erase the planet's signal entirely. The plots in `figures/LC_sigmavalues/` show this. Choosing sigma carefully keeps the real signal while removing bad points.

Alternatively, `sigma_upper` and `sigma_lower` set separate thresholds for points above and below the median. `sigma_upper` handles upward spikes (cosmic rays, stellar flares), and `sigma_lower` handles downward points, which include the transits we want to keep. Good practice is to clip upward spikes aggressively and downward points gently. For now, I used sigma = 9, which gave the cleanest results.

Looking at the initial light curve, there is a repeating pattern of dips in the flux, but the orbital period of Kepler-8b is not yet clear. More processing is needed.

## Creating the Periodograms

A periodogram measures how strongly different periods (or frequencies) are present in a light curve, which lets us find repeating patterns. Two common methods are the Lomb-Scargle periodogram and the Box Least Squares (BLS) periodogram.

When I ran both, the Lomb-Scargle periodogram peaked at about 1.76 days, while BLS peaked at about 3.520 days. The Lomb-Scargle periodogram also had many other strong peaks instead of one clear peak.

The Lomb-Scargle method asks, "At what frequency does a sine wave best fit the data?" It tests many frequencies and measures how well a sine wave explains the data at each one. A transit is a short dip, not a smooth wave, so a sine wave fits it poorly. Lomb-Scargle then spreads the signal across harmonics: multiples of the true frequency. Its 1.76-day peak is exactly half the true period (twice the frequency), which is a harmonic of the real 3.52-day signal.

The BLS method instead searches for repeating box-shaped dips. For each trial period, it folds the light curve on that period and fits a box-shaped dip. When the trial period matches the true orbital period, all the transits line up and the box fits well, producing a strong peak. That is why BLS shows one large peak at 3.520 days.

Because a transit is approximately a short, box-shaped dip, BLS matches its shape much better than a sine wave does. Lomb-Scargle is better suited to stars whose brightness varies smoothly, such as pulsating variable stars. For these reasons, I used BLS for the rest of the analysis.

## Folding the Light Curve

Folding stacks every orbit on top of the others using the orbital period. I used the period at the highest BLS peak, about 3.520 days, because it best explains the repeating pattern. I also used the BLS transit time, `t0_bls`, as the reference mid-transit time, so the center of the transit lands at time 0.

After folding, each point's time is converted to its time relative to the nearest mid-transit. Lightkurve's `fold()` gives this in days by default, from about −1.76 to +1.76 days, not as a fraction of the orbit. Transits from different orbits then overlap, which makes the shape and depth of the transit much easier to see and measure.

While the planet blocks part of the star's visible disk, the measured flux drops slightly. Once the planet moves off the disk, the flux returns to its normal level. The time between transits gives the orbital period, and the depth of the dip tells us the size of the planet relative to the star.

Before processing, the light curve also contains slow brightness changes that have nothing to do with the planet, such as starspots rotating in and out of view and instrumental drift. Combined with point-to-point scatter, these make a shallow transit hard to measure by eye.

The BLS search returned a transit epoch of `t0_bls = 353.6118820626667`. This is the time of one mid-transit in BKJD (Barycentric Kepler Julian Date, which is BJD − 2,454,833), the time system used by Kepler data. Every other transit is placed relative to this time and the orbital period. If either value is wrong, the folded transits will not line up exactly, and the stacked dip gets smeared out and looks shallower.

## Flattening and Binning the Light Curve

Flattening removes slow, large-scale trends. Lightkurve's `flatten()` fits a smooth curve (a Savitzky-Golay filter) to the light curve and divides it out, leaving a flat baseline near 1.0. Binning then averages nearby points together, using the `time_bin_size` discussed below, to reduce scatter without erasing the transit shape.

Together, flattening removes the slow trends and binning reduces the remaining short-term scatter. The result is a light curve where the transit stands out clearly against a flat, low-noise baseline.

The flattened, folded light curve shows a clear, repeated dip in the brightness of KIC 6922244, consistent with Kepler-8b transiting the star. Because data from many orbits are stacked, random scatter averages out and the transit signal becomes much clearer than in any single transit.

## Testing Bin Sizes and Flattening Window Lengths

### Bin size

Why use `time_bin_size = 0.01`? Binning averages all the data points within each time window (in days) into a single point. A bin size of 0.01 days averages everything within each ~14.4-minute window.

I tested bin sizes from 0.0001 up to 1.0 days (`figures/LC_diff_timebinsizes/`). Larger bins average more points, so the scatter decreases, but bins that are too large, like 1.0 day, are longer than the whole transit and smear out its shape. Smaller bins preserve the shape but average very few points, so the scatter stays large. Kepler-8b's transit lasts about 3.3 hours, so I chose 0.01 days (~14 minutes) as a middle ground: small enough to preserve the transit's shape, but large enough to reduce the scatter.

### Window length

Why use `window_length = 401`? To test this, I flattened the light curve with window lengths of 101, 201, 401, and 801. The window length is measured in data points, and it controls the timescale of the trend Lightkurve removes. At long cadence (one point every ~29.4 minutes), 401 points is about 8 days. Smaller windows follow shorter-term changes, and larger windows follow only slower changes.

I measured the depth for each window using the same transit regions. Because the light curve is folded so that time 0 is mid-transit, I defined the in-transit region as −0.02 < t < 0.02 days and the out-of-transit region as t < −0.1 or t > 0.1 days. The gap between these regions skips ingress and egress, the sloped parts of the transit where the planet is only partly covering the star. This way, F_in measures the deepest part of the transit and F_out measures the normal brightness.

F_in is the median flux in the in-transit region, and F_out is the median flux in the out-of-transit region. The median is less affected by scattered points than the mean. The transit depth is

δ = (F_out − F_in) / F_out

| Window length (points) | Transit depth |
| --- | --- |
| 101 | 0.585% |
| 201 | 0.775% |
| 401 | 0.819% |
| 801 | 0.860% |

The depth increased from 0.585% at 101 points to 0.860% at 801 points, an increase of about 47%. This shows that the measured depth depends on the flattening window.

A larger window gives a smoother trend that does not follow the transit, so more of the dip survives flattening. A smaller window follows shorter changes and partly follows the transit itself, which removes some of the dip and makes it look shallower. The plots in `figures/LC_diff_windowlengths/` show the transit getting deeper as the window increases.

I chose a window of 401 points as a compromise: it removes the slower variations while keeping a clear transit. With this window, the Quarter 4 depth is 0.819%. Since the window choice changes the depth noticeably, it is an important source of uncertainty in this analysis.

## Calculating Rp/R★

After flattening and folding the light curve, I estimated the size of the planet relative to its star using

Rp/R★ = √δ

where Rp is the planet's radius, R★ is the star's radius, and δ is the transit depth. This works because the depth is approximately the fraction of the star's disk covered by the planet's disk, and each disk's area is proportional to its radius squared.

Using a 401-point window, I measured F_in = 0.99182 and F_out = 1.00001, giving δ = 0.00819 (0.819%). Taking the square root gives Rp/R★ = 0.090, so the radius of Kepler-8b is about 9.0% of the radius of its host star. As a check, squaring the unrounded ratio (0.0905) returns the depth, about 0.82%. In other words, Kepler-8b blocks about 0.82% of its star's light during each transit.

## Calculating the Planet's Radius

The radius ratio gives the size of Kepler-8b relative to its star, but not its physical radius. To find the physical radius, I multiplied the ratio by the radius of Kepler-8, 1.486 R☉ (Jenkins et al. 2010), and converted from solar radii to Jupiter radii using 1 R☉ ≈ 9.731 R_J (based on Jupiter's equatorial radius). This gave a planet radius of 1.308 R_J. I used the stellar radius from the same paper as the published planet radius so that both values rest on the same assumptions about the star.

I then compared my result to the published radius of Kepler-8b, 1.419 R_J (Jenkins et al. 2010):

percent difference = |calculated radius − published radius| / published radius × 100

My radius was smaller than the published value by about 7.8%. Part of this difference comes from the relation Rp/R★ = √δ, which assumes the star is equally bright across its whole disk. Real stars are dimmer near their edges (limb darkening), and Kepler-8b does not cross the center of its star. Its impact parameter, the distance of its path from the star's center in units of the star's radius, is about 0.72, so it crosses closer to the dimmer edge. Because the planet blocks a dimmer part of the star, the transit is shallower than (Rp/R★)², so √δ underestimates the planet's size. Other sources of difference include uncertainty in the measured depth, the choice of flattening window, the definitions of the in-transit and out-of-transit regions, using a single quarter (Quarter 4), and uncertainty in the stellar radius.

## Comparing Quarters

Up to this point, I used Quarter 4. Kepler observed in roughly 90-day blocks called quarters, rotating the spacecraft between each one. Kepler-8 was observed in 18 quarters (Quarters 0–17), about four years in total. Quarter 0 lasted only ~10 days and Quarter 17 about a month, so those two contain fewer transits.

I measured the depth in each quarter separately. In these per-quarter measurements, I defined the in-transit region as |t| < 0.05 days and the out-of-transit region as |t| > 0.15 days from mid-transit. F_out was 1.00000–1.00001 in every quarter.

| Quarter | F_in (before fix) | Depth (before fix) | F_in (after fix) | Depth (after fix) |
| --- | --- | --- | --- | --- |
| 0 | 0.99134 | 0.866% | 0.99134 | 0.866% |
| 1 | 0.99129 | 0.872% | 0.99129 | 0.871% |
| 2 | 0.99339 | 0.661% | 0.99128 | 0.873% |
| 3 | 0.99295 | 0.704% | 0.99129 | 0.872% |
| 4 | 0.99242 | 0.758% | 0.99129 | 0.871% |
| 5 | 0.99365 | 0.635% | 0.99141 | 0.859% |
| 6 | 0.99355 | 0.645% | 0.99135 | 0.865% |
| 7 | 0.99310 | 0.690% | 0.99134 | 0.866% |
| 8 | 0.99130 | 0.870% | 0.99134 | 0.866% |
| 9 | 0.99384 | 0.616% | 0.99134 | 0.866% |
| 10 | 0.99333 | 0.667% | 0.99142 | 0.859% |
| 11 | 0.99276 | 0.724% | 0.99133 | 0.867% |
| 12 | 0.99189 | 0.811% | 0.99127 | 0.873% |
| 13 | 0.99325 | 0.675% | 0.99131 | 0.869% |
| 14 | 0.99134 | 0.866% | 0.99131 | 0.869% |
| 15 | 0.99134 | 0.866% | 0.99133 | 0.867% |
| 16 | 0.99144 | 0.856% | 0.99143 | 0.857% |
| 17 | 0.99129 | 0.871% | 0.99132 | 0.868% |

Before the fix, the orbital period stayed at about 3.520 days in every quarter, but the depths ranged from 0.616% to 0.872%, a difference of about 29%.

To find the cause, I reran the analysis with long-cadence data (one measurement about every 30 minutes) specified for every quarter. Before, I had not specified a cadence, so some quarters downloaded long-cadence data and others downloaded short-cadence data (one measurement every minute), which is not available for every quarter. This mattered because `flatten(window_length=401)` measures its window in data points, not time. For long-cadence data, 401 points span about 8 days, much longer than the ~3.3-hour transit. For short-cadence data, they span only about 6.7 hours, so flattening partly removed the transit and made it look shallower. Once every quarter used long-cadence data, the depths agreed closely, ranging from 0.857% to 0.873% (a difference of about 1.8%), with a mean of 0.867%.

I also refined the period search. My original period grid tested values every 0.01 days, so BLS could only choose 3.520 days. My earlier BLS run on the combined quarters gave a period of about 3.522 days, so I narrowed the search to 20,000 evenly spaced periods between 3.4 and 3.6 days (a step of about 0.00001 days). This let BLS find a period of about 3.5225 days and made the folded transits line up more precisely, although the cadence fix removed most of the variation in depth.

Note: when building these tables, I converted F_in and F_out with `float()`. Lightkurve stores flux as Astropy objects with units and masks, and rounding them or putting them into a table caused errors. Converting them to plain numbers fixed this.

## Combining the Quarters

To check my results over a longer baseline, I combined all the quarters. I removed invalid measurements and outliers and flattened each quarter separately, then stitched the processed light curves together. I folded the combined light curve on the orbital period and binned it to make the transit easier to see. This used about four years of data instead of Quarter 4 alone.

For the stitched light curve, my median-based depth was 0.868%, which agrees with the average of the individual quarters. I compared this with the BLS depth estimate of 0.839%, a difference of about 3%. The difference comes from how BLS models a transit: as a flat-bottomed box, as if the star were equally bright across its whole disk and the flux dropped to one constant level. Because of limb darkening, a real transit is U-shaped instead. When BLS fits a flat box across the whole transit, it averages the shallower edges of the transit with the deeper center, which pulls its depth estimate down. My median method only measures the deepest part, so it gives a larger value.

## Modeling the Transit with batman

So far, I estimated the depth by comparing median fluxes inside and outside the transit, and I estimated the planet's size with Rp/R★ = √δ. Both methods treat the transit as a simple drop in brightness and assume the star is equally bright across its disk. As discussed above, limb darkening gives a real transit a curved, U-shaped bottom, and the depth depends on which part of the star the planet crosses.

To account for this, I used the Python package batman (Kreidberg 2015) to generate a physical transit model. I used the published parameters for Kepler-8b from Jenkins et al. (2010): an orbital period of 3.52254 days, a radius ratio of Rp/R★ = 0.09809, a scaled semi-major axis (orbital distance divided by the star's radius) of a/R★ = 6.97, an inclination of 84.07°, and a circular orbit. Because Kepler's long-cadence data averages each measurement over 29.4 minutes, I set the model to average over the same exposure time so it could be compared fairly with the data. With the Python Package batman, one can use different types of limb-darknening models affect the shape of an exoplanet transit light curve. 

## Comparing Limb-Darkening Laws

I also tested how different limb-darkening laws affect the shape of the modeled transit. BATMAN supports several ways of describing how the star's brightness decreases from its center toward its edge. I compared four laws: uniform, linear, quadratic, and nonlinear. The uniform law assumes the star has equal brightness across its entire disk, while the other three use coefficients to describe the decrease in brightness toward the edge.

For each law, I assigned a set of limb-darkening coefficients and generated a transit model using the same orbital parameters. I then compared each model with the observed, folded Kepler-8b light curve using root mean square error (RMSE). RMSE measures the average size of the differences between the observed and modeled flux, so a lower value indicates a closer match.

| Limb-Darkening Law | RMSE |
| --- | --- |
| Uniform | 0.000633 |
| Linear | 0.000554 |
| Quadratic | 0.000545 |
| Nonlinear | 0.000500 |

The nonlinear law produced the lowest RMSE (0.000500), followed by the quadratic law (0.000545), linear law (0.000554), and uniform law (0.000633). This suggests that the nonlinear model reproduced the observed transit more closely among the four models tested. The uniform law had the highest error, which supports the importance of accounting for the decrease in stellar brightness toward the edge of the star.

However, the coefficients for each law were assigned rather than fitted to the observed data. This means the comparison only shows how well these particular coefficient values reproduced the light curve, not how well each law could perform with optimized coefficients. The nonlinear law also has four coefficients, compared with two for the quadratic law and one for the linear law, giving it more flexibility. A more complex model may produce a lower RMSE simply because it has more adjustable parameters.

## References

Jenkins, J. M., Borucki, W. J., Koch, D. G., et al. 2010, "Discovery and Rossiter-McLaughlin Effect of Exoplanet Kepler-8b," *The Astrophysical Journal*, 724, 1108. https://arxiv.org/abs/1001.0416

Kreidberg, L. 2015, "batman: BAsic Transit Model cAlculatioN in Python," *Publications of the Astronomical Society of the Pacific*, 127, 1161. https://arxiv.org/abs/1507.08285



 
