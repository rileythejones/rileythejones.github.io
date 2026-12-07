---
layout: post
title: "Alfalfa near Brawley lost greenness before the 2024 irrigation pause"
tags: [earth analytics, remote sensing, agriculture, Colorado River]
---

Riley Jones

In the summer of 2024, the Imperial Irrigation District paid Imperial Valley growers to pause irrigation on alfalfa as part of a Colorado River conservation program. The [district's enrollment register](https://www.iid.com/home/showpublisheddocument/22867/638802188169430000) lists 85,883 acres of alfalfa. The earliest shutoffs were scheduled for August 13. I pulled satellite imagery around Brawley, California, expecting to see alfalfa turn brown after the water stopped. What caught my eye was how much greenness it had already lost by August 11.

Between July 11–26 and July 27–August 11, median alfalfa greenness near Brawley fell from 0.503 to 0.334 on the normalized difference vegetation index (NDVI), where higher numbers mean greener vegetation. I compared those two 16-day windows from 2008 through 2025. They start on days 193 and 209 of each year, one calendar day later in nonleap years. The July 2024 drop was the steepest in the 18-year record. By the second reading, alfalfa was less green than in the same period of any of the 16 pre-program summers, once I used each year's map to find where alfalfa was growing.

## Which land counts as alfalfa?

When I first ran the numbers, I followed the same 3,673 satellite cells backward through time using USDA's 2024 crop map, keeping cells with at least 80% alfalfa cover. That gave me a strange result. During August 28–September 12, the one full satellite period inside every enrolled alfalfa schedule, 2024 actually came out greener than 12 of the 16 earlier years. But a field growing alfalfa in 2024 could easily have been fallow or planted in something else back in 2008.

![Three summer periods comparing the 2024 median with earlier readings at the same coordinates and with earlier readings on land mapped as alfalfa in each year.]({{ site.baseurl }}/img/imperial-valley/07-crop-baselines.png)

*Each circle is one earlier summer, the vertical tick marks the median of those 16 summers, and the green diamond is 2024. The two rows give different answers because fields rotate.*

Pulling the [USDA Cropland Data Layer](https://pdi.scinet.usda.gov/image/rest/services/CDL_WM/ImageServer) for each year individually changed the baseline. Late-August 2024 stayed at 0.272, while the 16-year median rose to 0.424. Even the lowest earlier summer came in at 0.285. Annual crop maps have their own limits. [Lark et al. (2021)](https://doi.org/10.3390/rs13050968) found that crop labels are more accurate for some crops and years than others, so an apparent change can come from a classification error. Still, if I want to know how green alfalfa usually is in August, I'd rather compare fields that were actually mapped as alfalfa that year.

As a second check, I kept only cells mapped as alfalfa in both 2024 and the year I was comparing it with. For July, each cell also needed good readings in both July windows of both years. Depending on the year, that left 870 to 2,472 matched cells. The July 2024 decline came out larger in all 17 comparisons, including 2025. I matched the late-August readings separately, keeping cells with good data in that period in both years. Greenness was lower in 2024 than in all 16 pre-program summers.

## Where the July decline happened

Across the 16 baseline summers, alfalfa mapped in each year dropped a median of 0.084 NDVI between the two July windows. The [18-year ranking](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/04-july-ranking.png) puts 2013 closest to 2024, with a drop of 0.131 compared with 0.169 in 2024.

![A cell-by-cell map of the Brawley area. Rust indicates a decrease in greenness between the July readings and teal indicates an increase.]({{ site.baseurl }}/img/imperial-valley/05-july-change-map.png)

*Each colored cell had a good MODIS reading in both July 11–26 and July 27–August 11, 2024. Rust marks a loss in greenness between those periods and teal marks a gain.*

A 250-meter [NASA Terra MODIS](https://doi.org/10.5067/MODIS/MOD13Q1.061) cell can overlap several fields at once. I used the 80% cover cutoff to limit how much neighboring crops could affect the reading. The [study-area figure](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/01-imperial-valley-crops.png) shows which cells made the cut. I tried 70% and 90% cover on the fixed 2024 map, and the July 2024 drop still ranked first at both. I also kept only good-quality observations (pixel-reliability flag 0). Restricting the July calculation to the exact same 3,523 cells observed on both dates barely moved the drop, from 0.1689 to 0.1692.

Out of those 3,523 cells, 2,621 (74%) lost greenness between the two July periods. That showed up on all four sides of Brawley, though the proportions varied. Greenness fell in 62% of cells southeast of town, 79% to the northwest, 87% to the northeast, and 90% to the southwest.

## Was July 2024 just hotter?

July 2023 gave me a way to check. At Imperial County Airport, the [NOAA station record](https://www.ncei.noaa.gov/pub/data/ghcn/daily/all/USW00003144.dly) shows that the average daily high rounded to 44.6°C in both July 2023 and July 2024. Yet alfalfa greenness dropped 0.064 in 2023 and 0.169 in 2024 using each year's crop map. The station reported highs on 26 days in July 2023 and 29 in July 2024, so I tried it again using just the 21 July calendar dates present in every year. On those dates, 2023 came out slightly hotter.

![Average July daily high versus change in alfalfa greenness. The 2023 and 2024 points have almost the same temperature and substantially different declines.]({{ site.baseurl }}/img/imperial-valley/06-july-heat.png)

*Each point pairs July heat with the change in greenness on that year's mapped alfalfa. The dashed line is an ordinary least-squares fit to the 16 pre-program summers (2008–2023).*

Across the 16 pre-program summers, July heat and the change in greenness were weakly correlated (r = −0.18). At 2024's temperature, the fitted line gives a decline of 0.091 NDVI, roughly half the drop that actually showed up. A monthly average at one airport still tells me little about how much water an individual field had during a hot week.

## What the district could check next

I also looked at 621 comparison cells growing mostly cotton, sugarbeets, onions, or lettuce in 2024. In the [comparison-crop figure](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/03-comparison-crops.png), their median greenness for June 9–24 was already down to 0.212. The lowest earlier reading for those coordinates in the same period was 0.412. With annual crops, planting and harvest dates can shift and the crop itself can change. I wouldn't use those cells as an untreated control.

In 2024, the district's alfalfa schedules ran 45 to 49 days. Greenness increased from early to late autumn in 72% of the 2,642 cells with good readings in both periods ([seasonal chart](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/figures/02-seasonal-ndvi.png)). In 2025, the [district schedules](https://www.iid.com/home/showpublisheddocument/23301/638979549076700000) show alfalfa fields starting their pauses on different dates in June, July, and August. There was no single 16-day period I could shade for all of them.

If I were evaluating this program for the district, I'd start with the weeks leading up to August 11. Had the fields that later enrolled already been cut or received their last water delivery earlier than nearby unenrolled alfalfa? In local field trials, [Montazar (2026)](https://ucanr.edu/sites/default/files/2026-05/Ag%20Briefs%20%20-%20May%202026%20final%20-%20accessible.pdf#page=8) saw a fully irrigated Imperial Valley alfalfa field green back up quickly after harvest, while a field under deficit irrigation stayed less green until watering resumed.

I'd want the district's enrollment records and field boundaries alongside cutting dates and delivery logs. With those in hand, I could use 10-meter Sentinel-2 imagery to follow neighboring enrolled and unenrolled fields separately. To put a number on the water savings, I'd still need the delivery or water-use records.

[Analysis notebook](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/imperial-valley-ndvi.ipynb) · [Portfolio analysis code](https://github.com/rileythejones/imperial-valley-ndvi/blob/main/portfolio_analysis.py)

## References

- Didan, K. (2021). *MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid, Version 6.1* (MOD13Q1). NASA Land Processes Distributed Active Archive Center. [Dataset DOI](https://doi.org/10.5067/MODIS/MOD13Q1.061) · [Vegetation index user guide](https://lpdaac.usgs.gov/documents/621/MOD13_User_Guide_V61.pdf)
- Imperial Irrigation District. *2024 Deficit Irrigation Program*. District register of enrolled crops, acreage, and irrigation schedules. [2024 register (PDF)](https://www.iid.com/home/showpublisheddocument/22867/638802188169430000)
- Imperial Irrigation District. *2025 Deficit Irrigation Program Summary*. [2025 district schedules (PDF)](https://www.iid.com/home/showpublisheddocument/23301/638979549076700000)
- Lark, T. J., Schelly, I. H., & Gibbs, H. K. (2021). Accuracy, bias, and improvements in mapping crops and cropland across the United States using the USDA Cropland Data Layer. *Remote Sensing*, 13(5), 968. [Article DOI](https://doi.org/10.3390/rs13050968)
- Montazar, A. (2026, May). Deficit irrigation in alfalfa reduces crop water use by 40 to 50 percent during summer. *Imperial County Agricultural Briefs*, 30(3), 32–36. University of California Cooperative Extension. [Field report (PDF)](https://ucanr.edu/sites/default/files/2026-05/Ag%20Briefs%20%20-%20May%202026%20final%20-%20accessible.pdf#page=8)
- NOAA National Centers for Environmental Information. *Global Historical Climatology Network Daily*. Imperial County Airport, California (USW00003144), July daily maximum temperatures, 2008–2025. [Station data](https://www.ncei.noaa.gov/pub/data/ghcn/daily/all/USW00003144.dly) · [Methods and quality control, Menne et al. (2012)](https://www.ncei.noaa.gov/pub/data/ghcn/daily/papers/menne-etal2012.pdf)
- USDA National Agricultural Statistics Service. *Cropland Data Layer*. Annual classifications for California, 2008–2025. [SCINet crop map service](https://pdi.scinet.usda.gov/image/rest/services/CDL_WM/ImageServer) · [Companion image service](https://pdi.scinet.usda.gov/image/rest/services/CDLS_WM_GP/ImageServer)
