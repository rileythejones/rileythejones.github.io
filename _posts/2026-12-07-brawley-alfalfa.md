---
layout: post
title: "Alfalfa near Brawley lost greenness before the 2024 irrigation pause"
tags: [earth analytics, remote sensing, agriculture, Colorado River]
---

Riley Jones

August 13 was the first day Imperial Valley growers were scheduled to stop irrigating alfalfa under a paid Colorado River water conservation program, with 85,883 acres enrolled in the [Imperial Irrigation District register](https://www.iid.com/home/showpublisheddocument/22867/638802188169430000). I expected the satellite record near Brawley, California, to show an unusually brown stretch after the water stopped. What I hadn't expected was how much greenness alfalfa had already lost by August 11.

Between July 11–26 and July 27–August 11, median alfalfa greenness near Brawley fell from 0.503 to 0.334 on the normalized difference vegetation index (NDVI), where higher values mean greener vegetation. I compared the same two 16-day periods in every year from 2008 through 2025. They start on days 193 and 209, which fall one calendar day later in nonleap years. The 2024 decline was the largest in the 18-year record. By the second reading, alfalfa was already less green than it had been in the same period of all 16 summers before the program.

## Which land counts as alfalfa?

My first pass followed the same 3,673 satellite cells backward through time because USDA's 2024 crop map showed at least 80% alfalfa cover in each one. On that fixed set of coordinates, median greenness during August 28–September 12 (the one full satellite period inside every enrolled alfalfa schedule) was actually higher than in 12 of the 16 earlier years. The problem is that a field mapped as alfalfa in 2024 wasn't necessarily growing alfalfa in 2008.

![Three summer periods comparing the 2024 median with earlier readings at the same coordinates and with earlier readings on land mapped as alfalfa in each year.]({{ site.baseurl }}/img/imperial-valley/07-crop-baselines.png)

*Each circle is one earlier summer, the vertical tick marks the median of those 16 summers, and the green diamond is 2024. The two rows give different answers because fields rotate.*

When I brought in the [USDA Cropland Data Layer](https://pdi.scinet.usda.gov/image/rest/services/CDL_WM/ImageServer) for each individual year and selected that year's alfalfa, the comparison flipped. The late-August reading for 2024 was still 0.272, while the historical median rose to 0.424 and even the lowest earlier summer was 0.285. Tracking fixed 2024 coordinates mixes alfalfa with whatever rotated through those fields in earlier years, so the annual crop maps are the cleaner way to judge alfalfa itself. As [Lark et al. (2021)](https://doi.org/10.3390/rs13050968) found, crop-label accuracy still varies by crop and year, which means some mapped change can also come from classification error.

To check the July drop without relying on different fields in different years, I also ran a head-to-head comparison. For each comparison year, I kept only land mapped as alfalfa in both that year and 2024, with good satellite readings in both July periods of both years. That left 870 to 2,472 matched cells per July comparison. Even on that stricter sample, the July 2024 decline was larger in all 17 head-to-head comparisons, including 2025, and late-August greenness was lower in 2024 than in all 16 pre-program summers.

## Where the July decline happened

Across the 16 baseline summers, alfalfa mapped in each year typically dropped 0.084 NDVI between those two July readings, and the steepest earlier drop was 0.131 in 2013, compared with 0.169 in 2024 (see the [18-year ranking](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/04-july-ranking.png)).

![A cell-by-cell map of the Brawley area. Rust indicates a decrease in greenness between the July readings and teal indicates an increase.]({{ site.baseurl }}/img/imperial-valley/05-july-change-map.png)

*Each colored cell had a good MODIS reading in both July 11–26 and July 27–August 11, 2024. Rust marks a loss in greenness between those periods and teal marks a gain.*

At 250 meters across, a [NASA Terra MODIS](https://doi.org/10.5067/MODIS/MOD13Q1.061) cell can span parts of several fields, so I used the 80% cover rule to limit how much neighboring crops could affect the reading (mapped in the [study-area figure](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/01-imperial-valley-crops.png)). On the fixed 2024 map, the July decline still ranked first at both 70% and 90% cover thresholds. I also kept only good-quality observations (pixel-reliability flag 0), and restricting the calculation to the exact same 3,523 cells observed on both July dates barely moved the drop, from 0.1689 to 0.1692.

Greenness fell in 2,621 of those cells, or 74%, and the decline showed up on all four sides of Brawley: 62% of cells dropped southeast of town, compared with 79% in the northwest, 87% in the northeast, and 90% in the southwest. That spread still leaves plenty of room for individual growers to have been on different cutting or watering schedules.

## Was July 2024 just hotter?

At Imperial County Airport, the [NOAA station record](https://www.ncei.noaa.gov/pub/data/ghcn/daily/all/USW00003144.dly) shows that the average daily high rounded to 44.6°C in both July 2023 and July 2024, yet alfalfa greenness fell 0.064 in 2023 and 0.169 in 2024 using each year's crop map. Because the airport reported 26 days in July 2023 and 29 in July 2024, I also checked only the 21 July dates observed in every year, and 2023 actually came out slightly hotter.

![Average July daily high versus change in alfalfa greenness. The 2023 and 2024 points have almost the same temperature and substantially different declines.]({{ site.baseurl }}/img/imperial-valley/06-july-heat.png)

*Each point pairs July heat with the change in greenness on that year's mapped alfalfa. The dashed line is an ordinary least-squares fit to the 16 pre-program summers (2008–2023).*

July heat and the change in greenness were weakly correlated across the 16 pre-program summers (r = −0.18). At 2024's temperature, the fitted line gives a decline of 0.091 NDVI, roughly half of what happened. Even so, a monthly temperature average at one airport tells me little about how much water an individual field had available during a particularly hot week.

## What the district could check next

I also tracked 621 comparison cells growing mainly cotton, sugarbeets, onions, or lettuce in 2024, and their median greenness during June 9–24 was already down to 0.212, well below the prior minimum of 0.412 for those coordinates in the same satellite period (shown in the [comparison-crop figure](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/03-comparison-crops.png)). With annual crops, a shift in planting or harvest timing can create a huge gap before any conservation program begins, so I wouldn't use those cells as an untreated control.

The district's 2024 alfalfa schedules ran 45 to 49 days, and greenness increased from early to late autumn in 72% of the 2,642 cells with good readings in both periods (see the [seasonal chart](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/02-seasonal-ndvi.png)). In 2025, enrolled alfalfa fields started their irrigation pauses on different dates in June, July, and August. The [district schedules](https://www.iid.com/home/showpublisheddocument/23301/638979549076700000) had no single 16-day period in common to shade on the chart.

For a water manager, the key date in this record is August 11, because an evaluation that starts on August 13 misses the largest July decline in 18 years. What I'd want to know next is whether fields that later enrolled had already been cut or received their last water delivery earlier than nearby unenrolled alfalfa. In local field trials, [Montazar (2026)](https://ucanr.edu/sites/default/files/2026-05/Ag%20Briefs%20%20-%20May%202026%20final%20-%20accessible.pdf#page=8) observed that a fully irrigated Imperial Valley alfalfa field greened up quickly after harvest, while a field under deficit irrigation stayed less green until watering resumed. Because the satellite sample doesn't identify which fields enrolled, pairing field boundaries, cutting dates, and delivery logs with 10-meter Sentinel-2 imagery would let me compare enrolled and unenrolled fields directly instead of averaging them together inside a 250-meter MODIS cell. The actual water savings would still have to come from delivery or water-use records.

[Analysis notebook](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/imperial-valley-ndvi.ipynb) · [Portfolio analysis code](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/portfolio_analysis.py)

## References

- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid, Version 6.1* (MOD13Q1). NASA Land Processes Distributed Active Archive Center. [Dataset DOI](https://doi.org/10.5067/MODIS/MOD13Q1.061) · [Vegetation index user guide](https://lpdaac.usgs.gov/documents/621/MOD13_User_Guide_V61.pdf)
- Imperial Irrigation District. *2024 Deficit Irrigation Program*. District register of enrolled crops, acreage, and irrigation schedules. [2024 register (PDF)](https://www.iid.com/home/showpublisheddocument/22867/638802188169430000)
- Imperial Irrigation District. *2025 Deficit Irrigation Program Summary*. [2025 district schedules (PDF)](https://www.iid.com/home/showpublisheddocument/23301/638979549076700000)
- Lark, T. J., Schelly, I. H., & Gibbs, H. K. (2021). Accuracy, bias, and improvements in mapping crops and cropland across the United States using the USDA Cropland Data Layer. *Remote Sensing*, 13(5), 968. [Article DOI](https://doi.org/10.3390/rs13050968)
- Montazar, A. (2026, May). Deficit irrigation in alfalfa reduces crop water use by 40 to 50 percent during summer. *Imperial County Agricultural Briefs*, 30(3), 32–36. University of California Cooperative Extension. [Field report (PDF)](https://ucanr.edu/sites/default/files/2026-05/Ag%20Briefs%20%20-%20May%202026%20final%20-%20accessible.pdf#page=8)
- NOAA National Centers for Environmental Information. *Global Historical Climatology Network Daily*. Imperial County Airport, California (USW00003144), July daily maximum temperatures, 2008–2025. [Station data](https://www.ncei.noaa.gov/pub/data/ghcn/daily/all/USW00003144.dly) · [Methods and quality control, Menne et al. (2012)](https://www.ncei.noaa.gov/pub/data/ghcn/daily/papers/menne-etal2012.pdf)
- USDA National Agricultural Statistics Service. *Cropland Data Layer*. Annual classifications for California, 2008–2025. [SCINet crop map service](https://pdi.scinet.usda.gov/image/rest/services/CDL_WM/ImageServer) · [Companion image service](https://pdi.scinet.usda.gov/image/rest/services/CDLS_WM_GP/ImageServer)
