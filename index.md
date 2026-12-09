---
title: "Temporal and Spatial Dynamics of Heatwave-Wildfire Relationships over Africa"
abstract: |
  In this study we investigate the relationship between heatwaves and wildfire activity across two fire-prone regions in tropical Africa from 2003 to 2019. Using ERA5 reanalysis data, MODIS fire products, and satellite-derived climate indices, we examine trends in heatwave frequency, fire occurrence, and burned area. Results show a significant increase in heatwave events in both northern and southern regions; however, fire counts and burned areas declined, particularly in the north. Correlation analyses reveal only weak associations between heatwaves and fire activity, and causality tests using Liang information flow show limited directional influence. These findings suggest a decoupling of heat extremes from fire regimes in tropical Africa, highlighting the probable influence of other factors over purely climatic drivers.
acknowledgements: |
  We would like to express our sincere gratitude to Dr. Daniel Hagan and Dr. T.C. Lim Kam Sian for their invaluable insights and supervision throughout this study. Their guidance and expertise have been instrumental in shaping the direction and outcomes of this research. We deeply appreciate their constructive feedback.
---

:::{important} Reconstructed paper
This is a reconstruction of a paper originally published on Zenodo. It was converted to this platform without the authors' direct input, and its layout differs from the original. The version of record is at <https://zenodo.org/records/15126538>.
:::

+++ {"part": "summary"}

![A comic in five panels, with maps of Africa and charts. "Africa's wildfires and heatwaves have been shaped by climate and human activities for centuries. But do heatwaves always lead to more fires?" A map marks a northern and a southern fire region; wildfire seasons are November to April in the north and May to October in the south. "In the north, fire activity has decreased, even though heatwave events have increased": a climate researcher says "Despite higher temperatures, there's no clear trend in droughts, and the fire counts are declining", and a colleague adds "Maybe, it's better fire management or land-use changes!" "In the south, fire counts have slightly increased, but the burned area is shrinking": "More ignitions, but smaller fires. Moisture balance is improving!" "But heat extremes are still rising." "The impact of heatwaves on wildfires is complex. Regional differences in climate, fire management, and moisture levels matter!" Northern region: stable moisture, decreased fire count and burned area, increased drying. Southern region: increased moisture, increased ignitions, decreased burned area. "Heatwaves are increasing, but fires don't always follow the same pattern."](ISP2025-Heatwave-Wildfire-Africa-summary-public.png)

+++

# Introduction

The dynamics of heatwaves and wildfires in Africa have been shaped by both natural and anthropogenic factors over millennia (Padin et al., 2024; {cite:alp}`strydom2016`; {cite:alp}`justino2013`). Historically, fires were rare in the dense tropical forests of West and Central Africa due to the high moisture content and rapid decomposition rates, which limited fuel availability. However, the increasing frequency of wildfires in these regions can now be attributed to rising temperatures, prolonged droughts, and forest degradation [@wimberly2024].

In the past century, the incidence of heatwaves in Africa has received relatively little attention compared to other regions. For instance, only two heatwaves in sub-Saharan Africa have been recorded in the Emergency Events Database (EM-DAT) over the past 120 years, whereas Europe has documented 83 heatwaves in the last four decades [@oxford2020]. This discrepancy highlights a significant research gap regarding the historical prevalence and impacts of heatwaves across the African continent.

Climate change is expected to exacerbate these trends, with projections indicating a marked increase in the frequency and intensity of heatwaves. Understanding the historical context of heatwaves and wildfires in Africa is crucial for developing effective climate adaptation strategies and mitigating the impacts of these extreme weather events on vulnerable ecosystems and communities.

While the relationship between heatwaves and wildfires is globally relevant, its effects can vary significantly by region. In Africa, for example, the geographic and climatic diversity means that certain areas may experience more pronounced impacts due to local conditions, such as land use and vegetation types [@ngoungue2023; @kapwata2022]. The complex interplay between drought, heatwaves, and local ecology means that some regions may become increasingly susceptible to wildfires, while others may not experience the same level of impact [@gen2022]. Understanding this interrelationship is essential for developing effective strategies for wildfire management and mitigation, especially in regions where climate change is expected to exacerbate existing vulnerabilities.

## Research Question

This study seeks to answer the question: do long-term changes in heat waves frequency modulate wildfire risks in tropical Africa?

# Data and Methods

## Study Area and Time Frame

Our study focuses on two fire hotspot regions in tropical Africa, located just north and south of the equator ([](#fig-a2-total-fires)). These regions were chosen due to their high levels of fire activity within the African tropics. The temporal extent of our dataset spans from 2003 to 2019, as fire activity data from MODIS is consistent during this period. Further details are available in appendix A2.

The occurrence of fire events is contingent upon the fulfillment of specific preconditions. Adequate availability of combustible materials is a primary requirement, coupled with environmental factors conducive to sustained combustion following ignition [@wimberly2024]. We identify the fire seasons based on fire count data, which indicate the periods when environmental conditions are most favorable for fire ignition and spread. In the northern region, the fire season typically runs from November to April, while in the southern region, it occurs from May to October ([Fig. 1a](#fig-heatwave-fire)).

## Data Sources

To ensure ease of access and consistency, we use ERA5 reanalysis data [@munozsabater2019]. Specifically, hourly 2-meter temperature was used to calculate heat waves, which we defined as periods of at least three consecutive days where the daily maximum 2-meter temperature exceeds the 90th percentile. We also use 2-meter temperature and dew point temperature to calculate vapor pressure deficit (VPD), following the method described by {cite:t}`dee2011`. Additionally, we include annual CCI v2.7 land cover data [@c3s2019].

To identify dry conditions, we use the Global Standardized Precipitation-Evapotranspiration Index (SPEI) database [@begueria2014]. For fire data, we use NASA's Fire Information for Resource Management System (FIRMS) active fire data [@nasafirms2020] and the MODIS FireCCI 5.1 dataset [@lizundia2020]. All data is processed and spatially aligned to the 0.25-degree ERA5 grid. For further details, see Appendix A1.

## Analytical Methods

To get an insight into the large-scale dynamics of fire activity and heatwave occurrence at longer timescales, we aggregate data over the study areas to create annual time series and linear trends.

Additionally, for each grid cell in the study areas, we calculate monthly time series of the heatwave and fire metrics. We then calculate the Spearman’s rank coefficient for those variable pairs we want to test for correlation.

Further we calculate the rate of information flow after {cite:t}`liang2014` to test for a potential causal relationship between heatwave and fire metrics. This is also done for each monthly time series calculated for each grid cell.

We calculate both the Spearman coefficient and information flow for the full monthly time series and for time series with only the months that are inside the fire season.Because of the closeness to the equator of the study areas, spatial averages are calculated without latitudinal weighting.

# Results and Discussion

## Key Findings

Over the study period (2003–2019), our analysis of fire activity and associated climatic indices across tropical Africa reveal contrasting regional dynamics despite an overall increase in extreme heat events. Notably, while the frequency of heatwaves increased significantly ([Fig. 1d](#fig-heatwave-fire)), both fire count and burned area declined across our areas of interest ([Figs. 1e, 1f](#fig-heatwave-fire)).

:::{figure} figures/figure-1.png
:label: fig-heatwave-fire
:alt: Eight panels for the northern (blue) and southern (gold) study areas. (a) Mean fires per calendar month: the north peaks from November to April, the south from May to October. (b) to (f) Annual series with linear trends for 2003 to 2019 of VPD, SPEI, heatwave frequency, fire count and burned area; heatwave frequency rises in both areas, fire count and burned area fall, most in the north. (g) Map of the Spearman correlation between heatwave frequency and fire count over the two boxed areas. (h) Map of the information flow from heatwave frequency to fire count, near zero almost everywhere.

(a) Total number of fires for each area (Northern area in blue and Southern in gold). Long term per calendar month; (b) VPD - spatial averages, annual mean, fire seasons only; (c) SPEI - spatial averages, annual mean, fire seasons only; (d) Heatwave frequency spatial averages, annual mean, fire seasons only; (e) Total number of fires for each area per year; and (f) Burned area, spatial averages, annual mean, fire seasons only; (g) Spearman correlation between monthly average heat waves and fire count; (h) Information flow between monthly average heat waves and fire count.
:::

### Northern Region

In the northern region, the Standardized Precipitation Evapotranspiration Index (SPEI) exhibits no clear trend ([Fig. 1c](#fig-heatwave-fire)), suggesting a relatively stable long‐term balance between precipitation and evapotranspiration. Despite this stability, fire activity declined markedly, as evidenced by decreasing fire counts and burned area ([Figs. 1e, 1f](#fig-heatwave-fire)). The reduction in fire count indicates a lower frequency of ignition events—whether from natural causes such as lightning or human-induced activities—which may be attributed to improved fire management, shifts in land use, or changes in fuel availability. Concurrently, vapour pressure deficit (VPD) values, displayed a modest upward trend ([Fig. 1b](#fig-heatwave-fire)), indicating increased evaporative demand. However, the trends do not appear substantial, indicating that their corresponding influences may be not very significant as well. The combination of stable moisture conditions(SPEI) and only slight atmospheric drying (VPD) points towards a stronger influence of vegetation-driven, rather than atmosphere-driven, land–atmosphere regulation in these regions. This regulation limits the necessary conditions for wildfire ignition, resulting in reduced fire counts and burned area.

### Southern Region

In the southern region, SPEI shows a modest upward trend ([Fig. 1c](#fig-heatwave-fire)), indicative of a slight improvement in the moisture balance and a potential reduction in drought severity. In contrast to the north, fire count remained relatively stable ([Fig. 1e](#fig-heatwave-fire)), even as the burned area continued to decline ([Fig. 1f](#fig-heatwave-fire)). This suggests that although ignitions are staying at the same level, individual fires are either less extensive or are being more effectively contained. Similar to the northern region, the southern region also experienced an upward trend in heatwave frequency ([Fig. 1d](#fig-heatwave-fire)), reinforcing the influence of intensifying extreme temperature events.

## Discussion

While we initially hypothesized that the presence of heat waves during high fire-risk periods would increase the likelihood of fire activity, our analysis did not yield clear correlations or demonstrable causality between heatwave characteristics and fire events ([Fig. 1g-h](#fig-heatwave-fire), and details in appendices A3 and A4). This finding contrasts with studies in other regions, such as southern Europe, where severe wildfires are closely linked to reduced precipitation and/or elevated air temperatures during the summer season [@santos2024]. In these regions, negative trends in precipitation minus evapotranspiration (P-E) indicate intensifying drying, enhancing fire risks.

In tropical Africa, however, the influence of heatwaves appears more nuanced. Both regions studied experienced increasing heatwave frequency and atmospheric drying (VPD trends), but these climatic stresses did not directly translate into greater fire activity.

The contrasting trends between northern and southern regions can be partly attributed to differences in vegetation type, moisture availability, and human land use patterns. In the northern Sahelian zone, the gradual shift from grass-dominated savanna to woody shrubland also called ‘woody encroachment’ may have reduced fine fuel continuity, reducing the fire propagation potential [@stevens2017]. Meanwhile in the southern region, widespread agricultural expansion and more intensive fire management efforts have likely suppressed the spatial extent of fires [@andela2014; @archibald2016].

Long-term observations indicate that many parts of tropical Africa, particularly across the Sahel and southern savannas, have experienced increasing precipitation over recent decades [@zubkova2019]. Moreover, climatic feedbacks such as enhanced moisture retention due to vegetation adaptation could further decouple heatwave occurrence from fire spread [@veldman2015].

We assessed both the Spearman rank correlation and the Pearson linear correlation between heatwave frequency and fire count. While Spearman correlation ([Fig. 1g](#fig-heatwave-fire)) revealed widespread, albeit modest, positive relationships, Pearson correlation yielded weaker and more spatially constrained signals ([](#fig-a3-spearman) and [](#fig-a4-spearman-significance)). This suggests that the relationship between heatwaves and fire activity across tropical Africa is generally monotonic but not strictly linear. Nonetheless, the overall weak correlations observed across both methods underscore the limited direct coupling between heatwave events and fire activity in the study regions.

### Limitations

The spatial resolution of the ERA5 data (0.25 degrees) may have smoothed out some local variations in temperature and moisture, potentially affecting the accuracy of our heatwave and drought assessments. See Figures A2 and A3.

The temporal scope of our dataset (2003-2019) may not capture the full range of variability in fire regimes and climate extremes.

The MODIS fire products are known to not detect fires with small spatial extent [@roteta2019] and we may be underestimating fire counts and burned area.

While Spearman and Pearson correlations were both assessed, it remains possible that more complex, nonlinear relationships exist between heatwave frequency and fire activity that were not fully captured by these correlation methods.
