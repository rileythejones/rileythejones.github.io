---
layout: post
title: "Alfalfa near Brawley lost greenness before the 2024 irrigation pause"
tags: [earth analytics, remote sensing, agriculture, Colorado River]
---

Riley Jones

August 13 was the first day Imperial Valley growers were scheduled to stop irrigating alfalfa under a paid water conservation program. The district enrolled 85,883 acres. I expected the satellite record near Brawley to show an unusually brown stretch after the water stopped. What I hadn’t expected was how much greenness alfalfa had already lost by August 11. [Imperial Irrigation District enrollment register](https://www.iid.com/home/showpublisheddocument/22867/638802188169430000)

Between July 11–26 and July 27–August 11, median alfalfa greenness near Brawley fell from **0.503 to 0.334** on the normalized difference vegetation index (NDVI). Higher values mean greener vegetation. I compared those two 16-day satellite periods in every year from 2008 through 2025. **2024 had the largest decline.** By the second reading, alfalfa was already less green than in the same period of all 16 summers before the program.

## Which land counts as alfalfa?

My first pass followed the same 3,673 satellite cells backward through time. I chose them because USDA’s 2024 crop map showed at least 80% alfalfa cover in each one. During August 28–September 12, the one full satellite period inside every enrolled alfalfa schedule, those locations were greener than in **12 of 16** earlier years. But what was growing at those coordinates in 2008?

![Three summer periods comparing the 2024 median with earlier readings at the same coordinates and with earlier readings on land mapped as alfalfa in each year.]({{ site.baseurl }}/img/imperial-valley/07-crop-baselines.png)

*Each circle is one earlier summer, the vertical tick marks the median of those 16 summers, and the green diamond is 2024. The two rows give different answers because fields rotate.*

I brought in USDA’s crop map for **each year** and picked out that year’s alfalfa. The late-August reading for 2024 was still **0.272**, but now the historical median was **0.424**. Even the lowest earlier reading was **0.285**. Tracking the same coordinates had answered a question about land use. For a question about alfalfa, I’d use the annual crop maps. Lark et al. (2021) found that crop-label accuracy varies by crop and year, so a mapped change can also come from a classification error. [USDA Cropland Data Layer](https://pdi.scinet.usda.gov/image/rest/services/CDL_WM/ImageServer)

There’s another way to make the comparison. For each year, I kept only land mapped as alfalfa both then and in 2024, and required good satellite readings in both years. That gave me **870 to 2,472** cells per July comparison. The 2024 July decline was larger in **all 17 head-to-head comparisons**, including 2025. During the late-August period, the same land was less green in 2024 than in **all 16** pre-program years.

## Where the July decline happened

The typical decline between the two July readings was **0.084 NDVI** for the alfalfa mapped in each of the 16 baseline years. The previous largest was **0.131** in 2013. In 2024 it was **0.169**. [18-year ranking]({{ site.baseurl }}/img/imperial-valley/04-july-ranking.png)

![A cell-by-cell map of the Brawley area. Rust indicates a decrease in greenness between the July readings and teal indicates an increase.]({{ site.baseurl }}/img/imperial-valley/05-july-change-map.png)

*Each colored cell had a good MODIS reading in both July 11–26 and July 27–August 11, 2024. Rust marks a loss in greenness between those periods and teal marks a gain.*

At 250 meters across, a MODIS cell can cover parts of several fields. I chose the 80% threshold to limit how much another crop could affect the reading. Using the fixed 2024 map, the July decline still ranked first at 70% and 90%. I also kept only good observations (pixel-reliability flag 0). Using the exact same **3,523 cells** on both July dates changed the decline from 0.1689 to 0.1692. [NASA Terra MODIS vegetation indices](https://doi.org/10.5067/MODIS/MOD13Q1.061) · [Study-area map]({{ site.baseurl }}/img/imperial-valley/01-imperial-valley-crops.png)

Greenness fell in **2,621 cells, or 74%**. The drop reached all four sides of Brawley. Southeast of town, 62% of cells declined, compared with 79% in the northwest, 87% in the northeast and 90% in the southwest. That leaves room for individual growers to have been on quite different schedules.

## Was July 2024 just hotter?

At Imperial County Airport, the average daily high rounded to **44.6°C (112.3°F)** in both July 2023 and July 2024. Greenness fell **0.064** in 2023 and **0.169** in 2024 using each year’s alfalfa map. The airport reported 26 days in July 2023 and 29 in July 2024. When I kept only the 21 July dates observed in every year, 2023 came out slightly hotter. [NOAA station record](https://www.ncei.noaa.gov/pub/data/ghcn/daily/all/USW00003144.dly)

![Average July daily high versus change in alfalfa greenness. The 2023 and 2024 points have almost the same temperature and substantially different declines.]({{ site.baseurl }}/img/imperial-valley/06-july-heat.png)

*Each point pairs July heat with the change in greenness on that year’s mapped alfalfa. The dashed line is an ordinary least-squares fit to the 16 pre-program summers (2008–2023).*

At the 2024 temperature, the fit gives a decline of **0.091**, about half the observed drop. Monthly temperature at one station tells me little about how much water an individual field had available during a hot week.

## What the district could check next

The crop map also included 621 comparison cells growing mainly cotton, sugarbeets, onions or lettuce in 2024. Their June greenness was already down to **0.212**, below the prior minimum of **0.412** for those coordinates. With annual crops, a change in planting or harvest can produce a large difference before an irrigation program begins. I wouldn’t use those cells as an untreated control. [Comparison-crop figure]({{ site.baseurl }}/img/imperial-valley/03-comparison-crops.png)

The district’s 2024 alfalfa schedules ran 45–49 days. Greenness recovered later in the season in 72% of the 2,642 cells with good readings in both early and late autumn. In 2025, some enrolled fields stopped irrigation in June and July and others in August and September, so there’s no common 2025 pause to shade on the seasonal chart. [Seasonal chart and observation windows]({{ site.baseurl }}/img/imperial-valley/02-seasonal-ndvi.png) · [2025 district schedules](https://www.iid.com/home/showpublisheddocument/23301/638979549076700000)

For a water manager, the important date is **August 11**. An evaluation that starts on August 13 misses the largest July decline in this record. I’d want to know whether fields that later enrolled had already been cut or received their last delivery earlier than nearby unenrolled alfalfa. Montazar (2026) observed that a fully irrigated Imperial Valley alfalfa field greened up quickly after harvest, while a field under deficit irrigation stayed less green until watering resumed. The satellite sample doesn’t identify enrollment. Field boundaries, cutting dates and delivery logs would let me compare those fields directly, with 10-meter Sentinel-2 imagery to see changes that a MODIS cell averages together. The water savings themselves would have to come from delivery or water-use records.

[Analysis notebook](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/imperial-valley-ndvi.ipynb) · [Portfolio analysis code](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/portfolio_analysis.py)

## References

- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid, Version 6.1 (MOD13Q1).* NASA Land Processes Distributed Active Archive Center. [Dataset DOI](https://doi.org/10.5067/MODIS/MOD13Q1.061) · [Vegetation index user guide](https://lpdaac.usgs.gov/documents/621/MOD13_User_Guide_V61.pdf)
- Imperial Irrigation District. *2024 Deficit Irrigation Program.* District register of enrolled crops, acreage and irrigation schedules. [2024 register (PDF)](https://www.iid.com/home/showpublisheddocument/22867/638802188169430000)
- Imperial Irrigation District. *2025 Deficit Irrigation Program Summary.* [2025 district schedules (PDF)](https://www.iid.com/home/showpublisheddocument/23301/638979549076700000)
- Lark, T. J., Schelly, I. H., & Gibbs, H. K. (2021). Accuracy, bias, and improvements in mapping crops and cropland across the United States using the USDA Cropland Data Layer. *Remote Sensing, 13*(5), 968. [Article DOI](https://doi.org/10.3390/rs13050968)
- Montazar, A. (2026, May). Deficit irrigation in alfalfa reduces crop water use by 40 to 50 percent during summer. *Imperial County Agricultural Briefs, 30*(3), 32–36. University of California Cooperative Extension. [Field report (PDF)](https://ucanr.edu/sites/default/files/2026-05/Ag%20Briefs%20%20-%20May%202026%20final%20-%20accessible.pdf#page=8)
- NOAA National Centers for Environmental Information. *Global Historical Climatology Network Daily.* Imperial County Airport, California (USW00003144), July daily maximum temperatures, 2008–2025. [Station data](https://www.ncei.noaa.gov/pub/data/ghcn/daily/all/USW00003144.dly) · [Methods and quality control, Menne et al. (2012)](https://www.ncei.noaa.gov/pub/data/ghcn/daily/papers/menne-etal2012.pdf)
- USDA National Agricultural Statistics Service. *Cropland Data Layer.* Annual classifications for California, 2008–2025. [SCINet crop map service](https://pdi.scinet.usda.gov/image/rest/services/CDL_WM/ImageServer) · [Companion image service](https://pdi.scinet.usda.gov/image/rest/services/CDLS_WM_GP/ImageServer)
