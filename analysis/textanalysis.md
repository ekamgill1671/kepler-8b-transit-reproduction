### ANALYSIS

## Intro
I analyzed KIC-6922244, a hot Jupiter exoplanet of the star Kepler-8b. It is roughly 3,434 years away from the constellation Lyra, and I used this object to detect planetary transits.

## Initial Light Curve
To begin looking at whether or not this star had a transiting exoplanet, I first searched for the light curve, and I downloaded it, as well as removing NaNs (not a number values) and normalizing it. Normalizing the light curve is important, as it divides the values of a light curve by its median value. This scales the relative brightness data so that the median flux equals 1.0 (or percentage-based relative units), making it easier to analyze transit or variability signals, rather than having to look at large numbers. I held off on removing outliers for now since I want to get to that later and how it can significantly impact how a light curve can look if you aren't careful. 

I am also using the remove_outliers() function on the lightcurve in order to clean my data by removing things like telemetry glitches or harsh cosmic rays. "Sigma" defines the number of standard deviations a data point's absolute value of flux can be from the median before it is classified as an outlier and is deleted from the graph. Before I chose what value sigma could be, I used the initial light curve, and when I measured the noise, the main band of data (the stellar noise) had a total thickness from about 0.998 to 1.002. This means the standard deviation (σ) is roughly 0.001. As I measured the spikes, I noticed there were positive flare-like spikes shooting up to 1.010 and 1.012. I calculated the distance: a spike at 1.010 is 0.010 away from the center line (1.000). Divide that by the noise (0.010 / 0.001), and I got 10 sigma. Goal: I set sigma=8 or 9 since it is the sweet spot because it is just below the height of those huge cosmic ray or flare spikes (deleting them), but safely above the normal stellar noise band. Going below the values 8 or 9 makes it so that it slowly deletes points where the planet transits, as those points come to be seen as "outliers". Using a low sigma (e.g., sigma=3) will cause Lightkurve to treat the transit dip as "bad" data, deleting those points and completely erasing the planet's signal. In "data," you can see how a light curve will be impossible to read and try to find transits because it skews the data and prevents any viewings of a possibly independent threshold of a transit. It is important to choose the best sigma value to keep the integrity of a straight line.

Alternatively, one can also use sigma_upper and sigma_lower, which split the sigma control into two independent thresholds. Sigma_upper will set the threshold for positive spikes pointing upwards (e.g., cosmic rays, stellar flares, etc.). Sigma_lower will set the threshold for negative spikes pointing downward (e.g., independent light curve eclipses). Ideally, it would be best practice to clean the top spikes aggressively, but keep the bottom transits. For now, I am going to use sigma=9, as it is giving me the cleanest results.I may come back to this later/test this separately. 

Looking at the initial light curve, we can tell there is a pattern with the dips in the flux. However, right now it is difficult to determine the orbital period for the planet transiting Kepler-8b. There is still some digging that needs to be done for the light curves. 

## Creating the periodograms

A periodogram (for a light curve) can calculate the power of different frequencies or periods in a stellar light curve, essentially allowing us to find repeating patterns. Lomb-Scargle is useful when trying to find variable stars, exoplanets, etc.

However, it is important to note that there are two methods astronomers can use for a periodogram: the Box Least Squares Method (BLS) or Lomb-Scargle. Before I dive into the definition, let's see what happens when I use each method! When I used the Lomb-Scargle method, I noticed that it peaks at approximately 1.7600 days, while the BLS peaks at around 3.5200, which I also printed in the terminal. I can see that the Lomb-Scargle periodogram also has a lot of strange peaks, not showing a consistent "high peak" like the BLS.

The Lomb–Scargle method asks, “At what frequency does a sinusoidal model best fit the data?” It tests different frequencies and measures how well a sinusoidal model explains the observations at each one. A higher peak indicates stronger evidence for a periodic signal at that frequency. Because Lomb–Scargle searches for sinusoidal variations rather than transit-shaped dips, it can produce multiple prominent peaks from harmonics of the underlying signal, causing it hard to figure out when the planet transits. 

However, the box least squares method is also an algorithm that finds box-shaped features in a star's brightness over time. It tests multiple trial orbital periods, phase-folding the light curve over that period, and fitting a square-down "box" model to find periodic planetary transits. If a "trial" period (a period that is being tested by the BLS) can be matched with the true orbital period, the transit will produce a strong spike on the periodogram, which is why there is a huge peak at 3.5200 days (the period).

So, the reason the BLS method is used rather than Lomb-Scargle is that transiting exoplanets create a flat-bottomed, abrupt dip, and the BLS matches this geometric shape. The Lomb-Scargle periodogram looks for wave-like (also known as sinusoidal variations), which are better for finding variable stars. 

To conclude, that is why I am going to use the BLS method for the rest of the data that I will be analyzing.

## Folding the Light Curve

Understanding why transiting exoplanets rely on BLS rather than the Lomb-Scargle method, I began to test out "folding" the light curve. Folding the light curve stacks the light-curve cycles on top of one another using a specified orbital period. Here, I use the period with the highest power in the periodogram, approximately 3.520 days, because it is the period that best explains the repeating pattern in the data. Folding the light curve is useful because it converts the observation times into orbital phase using the approximate period found by BLS; measurements from different transits can be aligned. The individual transit signals in the light curve, as well as the overall shape and depth easier to measure. I also use the transit time corresponding to the maximum BLS and power, t0_bls, as the reference time when folding the light curve. This places the center of the detected transit at approximately phase 0. Folding converts the observation times into orbital phase, allowing measurements from different transits to be aligned. The individual transit signals then overlap, making the overall transit shape and depth easier to see and measure.

Because the planet blocks part of the star's visible surface, the measured flux decreases slightly during the transit. When the planet moves past the star, the flux returns to approximately its original level. The transit therefore appears in the light curve as a relatively short, repeated decrease in brightness. The time between these repeated transits gives information about the planet's orbital period, while the depth of the dip contains information about the relative sizes of the planet and its host star.

Before any processing, the raw light curve is dominated by stellar noise — slow brightness variations from things like star spots rotating in and out of view, instrumental drift, and other systematic effects that have nothing to do with the transiting planet. Against this noisy baseline, a transit signal as shallow as KIC 6922244's is difficult to pick out by eye; the dip is often smaller than the scatter in the surrounding data points.

# Flattening the Light Curve

Flattening removes these slow, large-scale trends by fitting and subtracting out the star's own long-term brightness variations, leaving behind a light curve centered around a flat baseline. Binning then averages groups of nearby data points together (using the `time_bin_size` discussed above), reducing point-to-point scatter without erasing the transit shape itself.

Applied together, flattening removes the slow trends that would otherwise obscure the transit, and binning suppresses the remaining short-term noise, which leaves a light curve where the transit dip stands out clearly against a flat, low-noise baseline, compared to the raw data where it's barely distinguishable from noise.

What happens when I plot the light curve? The resulting graph shows a clear, repeated dip in the brightness of Kepler-8b, the host star, which is consistent with a planet transiting in front of it. When I folded the light curve, Lightkurve used the orbital period I found earlier, 3.520 days, to convert each observation's time into an orbital phase. This lets measurements from different orbital cycles line up at the same point in the orbit and be compared directly, rather than staying spread out across the full multi-week observation window.

The result is a much clearer transit signal, since data from many individual cycles are effectively stacked on top of each other, averaging out noise that would otherwise obscure a single transit. The dip in normalized flux is consistent with KIC 6922244 passing in front of its host star and briefly blocking a small fraction of its light.

The BLS search also returned a best-fit transit epoch, `t0_bls = 353.6118820626667`, which marks the reference time (in the same time system as the Kepler data, typically BKJD (Barycentric Kepler Julian Date)) of one specific transit center used to anchor the phase-folding. Every other transit in the dataset is phased relative to this value combined with the orbital period — get either one wrong, and the folded transits would land at slightly different phases instead of stacking cleanly, smearing out the same dip your binning analysis was trying to avoid. 

# Testing Flattening Window Lengths & Binning the Folded Light Curve

But why should time_bin_size = 0.01? Why not a different number, and why is binning important? The parameter time_bin_size averages all the data points that fall within each time window (in days, since that's Lightkurve's default unit) to reduce noise and make the transit shape easier to see. A time_bin_size = 0.01 means you're averaging together every data point within a 0.01-day (~14.4-minute) window into a single point. I chose values for the time_bin_size ranging from 0.0001 all the way up to 1.0. As the number got larger, the stellar noise started to diminish. However, choosing a value that is too large, like 1.0, smears out the shape of the transit. On the other hand, as the number gets smaller, the stellar noise becomes more prominent because most of the data points are barely averaging anything, leaving the stellar noise. So, a small bin size makes the transit shape easier to see, but at the cost of a noisier-looking light curve overall. Given KIC 6922244's transit duration of a few hours, I settled on 0.01 days (~14 minutes) as a middle ground since it is small enough to preserve the transit's shape but large enough to reduce the stellar noise. 

Going along with this, why is the window_length equal to 401? What would happen if I chose different window_length values? Is there a difference? To test this, I flattened the light curve using four different window_length values: 101, 201, 401, and 801. The window_length controls the timescale over which Lightkurve estimates the underlying trend in the light curve. Smaller windows allow the flattening filter to respond to shorter-term variations, while larger windows produce a smoother estimate that primarily follows longer-term variations.

I then measured the transit depth for each flattened light curve using the same phase regions. Since I folded the light curve using the BLS-determined transit epoch, the center of the transit occurs at phase 0. I defined the central in-transit region as −0.02<phase<0.02 and the out-of-transit region as phase <−0.1 or phase>0.1. This intentional buffer zone between 0.02 and 0.1 (and -0.02 and -0.1) avoids the sloped edges of the transit (ingress and egress), where the planet is only partially covering the star. Measuring only the flat bottom and the flat baseline prevents skewing the brightness averages. The median flux in each region was used to estimate the typical in-transit and out-of-transit brightness. I then calculated the median flux within each region to obtain representative values for the in-transit and out-of-transit brightness by using the following equation: δ = = F out - F in/ F out. Depending on the value of the window length used, the transit depth changed. 

| Window length |  Transit depth |
| --------------||--------------|
|           101 |        0.585% |
|           201 |        0.775% |
|           401 |        0.819% |
|           801 |        0.860% |

The measured transit depth increased from 0.585% with a window length of 101 to 0.860% with a window length of 801. This corresponds to an increase of approximately 47% relative to the measurement using a window length of 101. These results show that the measured transit depth depends on the choice of flattening window.

As the window length increases, the estimated background trend becomes smoother and less responsive to short-timescale variations. As a result, the flattening process is less likely to follow the transit itself, leaving more of the transit signal intact and producing a deeper measured transit. In contrast, a smaller window is more responsive to short-timescale variations and can partially follow the transit when estimating the background trend. This can reduce the apparent depth of the transit in the flattened light curve.

This difference can be seen in the resulting light curves. The transit appears shallower with a window length of 101 and progressively deeper as the window length increases, with the deepest measured transit occurring at 801. This demonstrates that the choice of window_length can have a significant effect on the measured transit depth and is therefore an important source of uncertainty.

So, I selected a window_length of 401 as a compromise between the smaller and larger windows tested. It removes the slower variations in the light curve while retaining a clear transit signal. The comparison also demonstrates that the choice of detrending window is an important source of uncertainty in this analysis. The transit depth of window_length 401 is 0.819%, 


# Calculating Rp/Rstar

After flattening and folding the light curve, I estimated the size of the planet relative to its star using the relationship

Rp/R★ = √δ

where Rp is the planet's radius, R★ is the star's radius, and δ is the transit depth, the fraction of starlight blocked when the planet passes in front of the star. This works because the depth is approximately the fraction of the star's disk covered by the planet's disk, and the area of each disk is proportional to its radius squared.

Using a flattening window of 401 points, I measured F_in = 0.99182 and F_out = 1.00001, giving a transit depth of 0.819% (δ = 0.00819). Taking the square root gave a radius ratio of Rp/R★ = 0.090, meaning the radius of Kepler-8b is about 9.0% of the radius of its host star, KIC 6922244 (Kepler-8). As a check, squaring the unrounded ratio (0.0905) returns the depth, about 0.82%. In other words, Kepler-8b blocks about 0.82% of its star's light during each transit.

# Calculating Planet Radius

The radius ratio gives the size of Kepler-8b relative to its host star, but it does not give the planet's physical radius by itself. To find the planet's actual radius, I multiplied the radius ratio by the radius of Kepler-8, 1.486 R☉ (Jenkins et al. 2010), and converted from solar radii to Jupiter radii using 1 R☉ ≈ 9.731 RJ (based on Jupiter's equatorial radius). This gave a planet radius of 1.308 RJ. I used the stellar radius from the same paper as the published planet radius so that both values were based on the same assumptions about the star.

I then compared my result to the published radius of Kepler-8b, 1.419 RJ (Jenkins et al. 2010), using the percent difference:

percent difference = |calculated radius − published radius| / published radius × 100

My estimated radius was smaller than the published value by about 7.791%. Part of this difference comes from the simple relationship Rp/R★ = √δ, which assumes the star is equally bright across its whole disk. In reality, stars are dimmer near their edges (limb darkening), and Kepler-8b does not cross the center of its star; its impact parameter is about 0.72, so it passes closer to the dimmer edge. Because the planet blocks a dimmer part of the star, the transit is shallower than (Rp/R★)², so √δ underestimates the planet's radius. Other sources of difference include uncertainty in my measured transit depth, the choice of flattening window, the definitions of the in-transit and out-of-transit regions, the use of a single Kepler quarter (Quarter 4), and uncertainty in the stellar radius.

# Comparing different quarters and their effects on the transits

Up to this point, I have been using the fourth quarter, which is the fourth 90-day time segment that Kepler divided. In reality, Kepler-8 has a maximum of 18 quarters of data, which is approximately four years of observation. Each quarter can provide different data on the transit depths, the ratio of the planet's radius (Rp) to the star's radius (R*), etc. 

After calculating the transit depth and graphing each quarter in its own light curve, I was able to collect the following data:


<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Quarter</th>
      <th>F_in</th>
      <th>F_out</th>
      <th>Transit Depth (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>0.99129</td>
      <td>1.00000</td>
      <td>0.872</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>0.99339</td>
      <td>1.00000</td>
      <td>0.661</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>0.99295</td>
      <td>1.00000</td>
      <td>0.704</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>0.99242</td>
      <td>1.00001</td>
      <td>0.758</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5</td>
      <td>0.99365</td>
      <td>1.00000</td>
      <td>0.635</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6</td>
      <td>0.99355</td>
      <td>1.00000</td>
      <td>0.645</td>
    </tr>
    <tr>
      <th>7</th>
      <td>7</td>
      <td>0.99310</td>
      <td>1.00000</td>
      <td>0.690</td>
    </tr>
    <tr>
      <th>8</th>
      <td>8</td>
      <td>0.99130</td>
      <td>1.00000</td>
      <td>0.870</td>
    </tr>
    <tr>
      <th>9</th>
      <td>9</td>
      <td>0.99384</td>
      <td>1.00000</td>
      <td>0.616</td>
    </tr>
    <tr>
      <th>10</th>
      <td>10</td>
      <td>0.99333</td>
      <td>1.00000</td>
      <td>0.667</td>
    </tr>
    <tr>
      <th>11</th>
      <td>11</td>
      <td>0.99276</td>
      <td>1.00000</td>
      <td>0.724</td>
    </tr>
    <tr>
      <th>12</th>
      <td>12</td>
      <td>0.99189</td>
      <td>1.00000</td>
      <td>0.811</td>
    </tr>
    <tr>
      <th>13</th>
      <td>13</td>
      <td>0.99325</td>
      <td>1.00000</td>
      <td>0.675</td>
    </tr>
    <tr>
      <th>14</th>
      <td>14</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>15</th>
      <td>15</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>16</th>
      <td>16</td>
      <td>0.99144</td>
      <td>1.00000</td>
      <td>0.856</td>
    </tr>
    <tr>
      <th>17</th>
      <td>17</td>
      <td>0.99129</td>
      <td>1.00000</td>
      <td>0.871</td>
    </tr>
  </tbody>
</table>
</div>

Throughout the different quarters, our orbital period stays the same at approximately 3.520 days; however, unlike the orbital periods, the transit depths vary from 0.616% to 0.817%, almost a 30% difference between the depths (~28.05%)

To find out why the transit depth varied so much between quarters, I reran the analysis in a separate cell, this time specifying long-cadence data (one measurement about every 30 minutes) when downloading each quarter. Before, I hadn't specified a cadence, so some quarters downloaded long-cadence data, and others downloaded short-cadence data (one measurement every minute), which isn't available for every quarter. This mattered because flatten(window_length=401) measures its window in data points, not time. For long-cadence data, 401 points span about 8 days, much longer than the ~3.3-hour transit. For short-cadence data, they span only about 6.7 hours, so the flattening partly removed the transit and made it look shallower. Once every quarter used long-cadence data, the depths agreed closely, ranging from 0.857% to 0.873%, which is a 1.85% difference compared to the 28.05 earlier observed.

I also refined the period search. My earlier BLS run on the combined quarters gave an orbital period of about 3.522 days, but my original period grid only tested values every 0.01 days, so BLS could only choose 3.52. Since I already knew the period was close to 3.52 days, I narrowed the search to 20,000 evenly spaced periods between 3.4 and 3.6 days (a step of about 0.00001 days), which let BLS find a period of about 3.5225 days. This made the folded transits line up more precisely, although the cadence fix is what removed most of the variation in depth.

The adjustments to transit depths can be seen in this table here:

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Quarter</th>
      <th>F_in</th>
      <th>F_out</th>
      <th>Transit Depth (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>0.99129</td>
      <td>1.00000</td>
      <td>0.871</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>0.99128</td>
      <td>1.00001</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>0.99129</td>
      <td>1.00000</td>
      <td>0.872</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>0.99129</td>
      <td>1.00000</td>
      <td>0.871</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5</td>
      <td>0.99141</td>
      <td>1.00000</td>
      <td>0.859</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6</td>
      <td>0.99135</td>
      <td>1.00000</td>
      <td>0.865</td>
    </tr>
    <tr>
      <th>7</th>
      <td>7</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>8</th>
      <td>8</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>9</th>
      <td>9</td>
      <td>0.99134</td>
      <td>1.00000</td>
      <td>0.866</td>
    </tr>
    <tr>
      <th>10</th>
      <td>10</td>
      <td>0.99142</td>
      <td>1.00000</td>
      <td>0.859</td>
    </tr>
    <tr>
      <th>11</th>
      <td>11</td>
      <td>0.99133</td>
      <td>1.00000</td>
      <td>0.867</td>
    </tr>
    <tr>
      <th>12</th>
      <td>12</td>
      <td>0.99127</td>
      <td>1.00000</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>13</th>
      <td>13</td>
      <td>0.99131</td>
      <td>1.00000</td>
      <td>0.869</td>
    </tr>
    <tr>
      <th>14</th>
      <td>14</td>
      <td>0.99131</td>
      <td>1.00000</td>
      <td>0.869</td>
    </tr>
    <tr>
      <th>15</th>
      <td>15</td>
      <td>0.99133</td>
      <td>1.00000</td>
      <td>0.867</td>
    </tr>
    <tr>
      <th>16</th>
      <td>16</td>
      <td>0.99143</td>
      <td>1.00000</td>
      <td>0.857</td>
    </tr>
    <tr>
      <th>17</th>
      <td>17</td>
      <td>0.99132</td>
      <td>1.00000</td>
      <td>0.868</td>
    </tr>
  </tbody>
</table>
</div>

Note: when creating these tables, the F_in & F_out had to be a float(). Lightkurve stores flux as astropy objects with units and masks, and when I tried to round these values or put them into a table, the code gave an error. Converting them to plain numbers fixed this.

# Combining the Different Quarters

To investigate the consistency of my results across different Kepler quarters, I combined the observations after processing each quarter separately. I removed invalid measurements and outliers, then detrended each quarter to reduce long-term brightness variations that could obscure the transit signal. I combined the processed light curves and folded the data using the previously recovered orbital period of approximately 3.52 days, aligning the transits across the observations. Finally, I binned the folded light curve to make the transit easier to visualize. This allowed me to examine the transit signal across a longer observational baseline rather than relying on Quarter 4 alone. 

When stitching all the quarters together, the calculated depth came out to 0.868%, an average of all the quarters listed previously on the chart. However, I decided to use BLS's depth estimate, which was calculated at 0.839%, resulting in around a 3% error. This discrepancy can come from the fact that BLS models an exoplanet transit as a sharp, flat-bottomed rectangular box, assuming the star is uniformly bright across its entire disk, and the transit drops to a constant minimum brightness. However, stars exhibit limb darkening (appearing brightest at the center and dimmer near the edges) in light curves. Because of this, a real transit is U-shaped rather than a perfect box shape; when BLS fits a flat bottom across the entire transit duration, it averages the shallow ingress/egress slopes with the deeper center, pulling the estimated depth slightly downward.

# Modeling the Transit with batman

So far, I estimated the transit depth by comparing the median flux inside and outside the transit, and I estimated the planet's size using Rp/R★ = √δ. Both methods treat the transit as a simple drop in brightness and assume the star is equally bright across its whole disk. As I mentioned earlier, stars are dimmer near their edges (limb darkening), so a real transit has a curved, U-shaped bottom, and the depth depends on which part of the star the planet crosses.

To account for this, I used the Python package batman (Kreidberg 2015) to generate a physical transit model. I used the published parameters for Kepler-8b from Jenkins et al. (2010): an orbital period of 3.52254 days, a radius ratio of Rp/R★ = 0.09809, a scaled semi-major axis of a/R★ = 6.97, an inclination of 84.07°, and a circular orbit. 




 
