# Farming in the Mississippi Delta: Impacts of 2019 Flooding and Climate Change

The codebase for this project is located [here](https://github.com/sofieappel/earth_analytics_final_project).

## Introduction

The Mississippi Delta is a region of rich soil and history. The Yazoo and Mississippi Rivers intersect at the southern tip of this region. Trace these rivers north, and the land in between the two rivers is extremely fertile due to the nutrients the rivers both provide. This land has been utilized by humans for thousands of years with first agricultural practices starting in 1000 B.C. (Wilson). 

While the land remains some of the most fertile in the United States, the region experiences high rates of poverty ranging from 30-40%, compared to the national average of 12% (U.S. Commission on Civil Rights). This, and its geographical location, makes it especially vulnerable to climate change. According to The U.S. Climate Vulnerability Index created by the Environmental Defense Fund, counties in the Mississippi Delta are some of the most vulnerable in the nation, most being ranked in the 98th percentile. 

One climate disaster that devastated the region was the 2019 Mississippi River flooding. Higher than average rains in 2018 and 2019 caused overflow from the Mississippi to backflow into the Yazoo River, leading to the Yazoo Backwater Flood of 2019 as well (Ashwell). This flooding led to damages to homes, infrastructure, and crops, flooding more than 500,000 acres of farmland and adding up to more than $800 million of losses in crops for the farming season.

<div style="text-align: center;">
  <img src="img/precipitation_trends.png" width="99%" >
</div>

*Figure 1: Average annual precipitation in Mississippi was much higher in 2019 than other years, leading to flooding in the state.*

This project investigates the impact of the 2019 Mississippi River floods, as well as the possible impacts climate change could bring to the region through the use of the Normalized Difference Vegetation Index (NDVI) and linear regression of climate variables and crop yield.


## Methods

Five datasets were used for this analysis, their uses are explained in the table below. 

|Dataset| Source |Purpose| Method of Access | 
|---|---|---|---|
|MS Delta regional authority| MARIS |Polygon data to narrow analysis to the MS Delta | API request |
| MODIS/Terra vegetation indices 16-day 250m | NASA| NDVI data to analyze impact of flooding on vegetation |API-based retrieval through NASA AppEEARS |
| Cropland data layer | USDA | Used to filter NDVI data to only farmland | Direct HTTP ZIP file download |
| Global summary of the year (GSOY) temperature and precipitation | NOAA| Used to investigate climate variables in the region| Direct csv file download|
|Commodity costs and returns | USDA| Crop yield and revenue data|Direct csv file download|

The MARIS MS Delta regional authority dataset was acquired to establish the geographic boundaries of the study area. This polygon was used to spatially filter the other datasets so that the analysis focused specifically on the Delta region. 

This analysis was split into two research questions: 

1. How did the 2019 flooding impact crops in the Mississippi Delta?
2. How are historical climate trends related to crop yields in the Mississippi Delta?
   
To investigate the first research question, MODIS NDVI raster data from 2017 to 2023 was obtained using NASA's AppEEARS data service. The USDA Cropland Data Layer was used to identify agricultural areas within the Mississippi Delta. The cropland data were reprojected to match the 250-meter NDVI raster resolution, and a mask was created to retain pixels where at least 50% of the pixel area was classified as cropland. NDVI values outside of these cropland areas were excluded. The spatial average NDVI across the remaining cropland pixels was then calculated for each observation date to examine changes in vegetation greenness over time. The use of NDVI in this context assumes that vegetation health is an indicator of crop health. 

<img src="img/ndvi_time_series.png" width="49%" />

*Figure 2: Average NDVI in the MS Delta showed a dip in peak value in 2019, the year of strong flooding in the region.*

The plot shows seasonal trends in average cropland NDVI, including a decrease in peak NDVI during 2019. This observation is further investigated in the Results section.

The second research question was investigated using historical climate data from NOAA's Global Summary of the Year (GSOY) dataset and crop yield data from the USDA Commodity Costs and Returns dataset. Historical data from 1997 to 2025 were collected to examine longer-term relationships between climate conditions and crop yield. 

Three csv files were directly downloaded from the USDA for crop yield data for cotton, rice, and soybeans. These datasets were concatenated to create a larger dataset that contained 14796 observations and 10 features, including commodity, category, item, units, size, region, country, year, value, and survey base year. For this analysis, the relevant features were commodity, item, value, and year. 

NOAA climate data were used to obtain average annual temperature and precipitiation measurements. Due to download size limitations with NOAA Climate Data Online, statewide Mississippi climate data were collected rather than data exclusively within the Mississippi Delta. This assumes that statewide climate trends provide a reasonable approximation of broader climate patterns in the Delta.

## Results

### NDVI before, during, and after the flood year:

<iframe type="text/html" src="img/mississippi_delta_nvdi.html" width="49%" height="500" style="border:none;"></iframe>

*Figure 3: NDVI decreased from 2018 to 2019, and increased back to usual in 2020.*

### Climate change investigation:

To investigate climate change in Mississippi, an ordinary least squares linear regression was run on temperature from 1997-2025. 

<img src="img/temperature_trendline.png" width="49%" />

*Figure 4: Average annual temperature has increased over time in Mississippi.*

This regression reveals that temperature has been climbing by about 0.11&deg;F every year, or about 3&deg;F over the 28 years of the study. 

Using a nested for loop, 6 additional linear regressions were run on three different crop yield types (cotton, rice, and soybeans) and two climate variables (average annual temperature and precipitation). Of the six regressions, only cotton yield versus temperature yielded statistically significant results. 

<img src="img/regressions.png" width="49%" />

*Figure 5: Cotton yield and temperature show a statistically significant relationship, where, as temperature increases, cotton yield increases as well.*

<img src="img/Cotton_TAVG_regression.png" width="49%" />

*Figure 6: Linear regression of cotton yield in the Mississippi Delta and average annual temperature in Mississippi.*

This regression showed as temperature increases, cotton yields increase as well.

## Interpretations

The NDVI map of the Delta region shows how July NDVI significantly decreased from 2018 to 2019, then rebounded in 2020. This study operates under the assumption that NDVI is an indicator of crop health and yield. 

The climate investigation reveals two known facts about climate and agriculture: temperatures are increasing on average due to climate change, and as temperature increases, cotton yield increases as well. This second finding is intuitive since cotton is often grown in warmer climates. There was not enough accessible data to what extreme temperatures may do to crop yields. 

Further research into extreme climate events and their impact on the region may be more revealing to how climate change will affect agriculture in the Mississippi Delta. 

## References

Ashwell, N., Brooks, M., Lacy C., Aust, P., Carter, E., Harvard, S., Vandevere, P. (2020). *Final Report: Survey of overlooked costs of the 2019 backwater flood in the Yazoo Mississippi Delta*. Mississippi State University Extension Service. https://extension.msstate.edu/publications/final-report-survey-overlooked-costs-the-2019-backwater-flood-the-yazoo-mississippi-delta 

Economic Research Service. (2026). *Commodity Costs and Returns*. U.S. Department of Agriculture. https://www.ers.usda.gov/data-products/commodity-costs-and-returns

Environmental Defense Fund. (2026). *The U.S. Climate Vulnerability Index*. https://map.climatevulnerabilityindex.org/map/cvi_overall/usa?mapBoundaries=Tract&mapFilter=0&reportBoundaries=Tract&geoContext=State

Mississippi Automated Resource Information System. (2024). *MS Delta Regional Authority*. https://maris.mississippi.edu/MARISdata/Boundaries/MS_DeltaRegionalAuthority_2024.zip 

National Aeronautics and Space Administration. (2026). *MODIS/Terra vegetation indices 16-day L3 global 250m SIN grid V006*. NASA Earthdata. https://www.earthdata.nasa.gov/data/catalog/lpcloud-mod13q1-006 

National Centers for Environmental Information. (2026). *Global summary of the year (GSOY)*. National Oceanic and Atmospheric Administration. https://www.ncei.noaa.gov/cdo-web/datasets#GSOY 

National Agricultural Statistics Service. (2026). *Research and science - Cropland data layer releases*. U.S. Department of Agriculture. https://www.nass.usda.gov/research-and-science/cropland/release 

U.S. Commission on Civil Rights. (2001). *Racial and ethnic tensions in American communities: Poverty, inequality, and discrimination Volume VII: The Mississippi Delta Report*. https://www.usccr.gov/files/pubs/msdelta/ch1.htm 

Wilson, Charles Reagan. (2004). *Mississippi Delta*. Southern Spaces. https://doi.org/10.18737/M7J59N
