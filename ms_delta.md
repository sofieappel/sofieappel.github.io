# Farming in the Mississippi Delta: Impacts of 2019 Flooding and Climate Change

## Introduction (background + motivation)

The Mississippi Delta is a region of rich soil and history. The Yazoo and Mississippi Rivers intersect at the southern tip of this region. Trace these rivers north, and the land in between the two rivers is extremely fertile due to the nutrients the rivers both provide. This land has been utilized by humans for thousands of years with first agricultural practices starting in 1000 B.C. (Wilson). 

Once colonized in the 1800s, cotton plantations replaced the forests and marshes with the exploitation of slave labor. 

While the land remains some of the most fertile in the United States, the region sees high rates of poverty ranging from 30-40%, compared to the national average of 12% (U.S. Commission on Civil Rights). 


losses during flooding

<div style="text-align: center;">
  <img src="img/precipitation_trends.png" width="49%" />
</div>

linked to climate change? marginalized communities more impacted

This project investigates the impact of the 2019 Mississippi River floods, as well as the possible impacts climate change could bring to the region. 


## Methods

Five datasets were used for this analysis, their uses are explained in the table below. 

|Dataset| Source |Purpose| Method of Access | 
|---|---|---|---|
|MS Delta regional authority| MARIS |Polygon data to narrow analysis to the MS Delta | API request |
| MODIS/Terra vegetation indices 16-day 250m | NASA| NDVI data to analyze impact of flooding on vegetation |Direct HTTP file download |
| Cropland data layer | USDA | Used to filter NDVI data to only farmland | API request |
| Global summary of the year temperature and precipitation | NOAA| Used to investigate climate variables in the region| Direct csv file download|
|Commodity costs and returns | USDA| Crop yield and revenue data|Direct csv file download|

This analysis was split into two research questions: 

1. How did the 2019 flooding impact crops in the Mississippi Delta?
2. How will climate change impact crop yields in the future for the region?



## Results

### NDVI before, during, and after the flood year:

<embed type="text/html" src="img/mississippi_delta_ndvi.html" width="49%" />

### Climate change investigation:

<img src="img/temperature_trendline.png" width="49%" />



## Interpretations


## References

Ashwell, N., Brooks, M., Lacy C., Aust, P., Carter, E., Harvard, S., Vandevere, P. (2020). *Final Report: Survey of overlooked costs of the 2019 backwater flood in the Yazoo Mississippi Delta*. Mississippi State University Extension Service. https://extension.msstate.edu/publications/final-report-survey-overlooked-costs-the-2019-backwater-flood-the-yazoo-mississippi-delta 

Economic Research Service. (2026). *Commodity Costs and Returns*. U.S. Department of Agriculture. https://www.ers.usda.gov/data-products/commodity-costs-and-returns

Mississippi Automated Resource Information System. (2024). *MS Delta Regional Authority*. https://maris.mississippi.edu/MARISdata/Boundaries/MS_DeltaRegionalAuthority_2024.zip 

National Aeronautics and Space Administration. (2026). *MODIS/Terra vegetation indices 16-day L3 global 250m SIN grid V006*. NASA Earthdata. https://www.earthdata.nasa.gov/data/catalog/lpcloud-mod13q1-006 

National Centers for Environmental Information. (2026). *Global summary of the year (GSOY)*. National Oceanic and Atmospheric Administration. https://www.ncei.noaa.gov/cdo-web/datasets#GSOY 

National Agricultural Statistics Service. (2026). *Research and science - Cropland data layer releases*. U.S. Department of Agriculture. https://www.nass.usda.gov/research-and-science/cropland/release 

U.S. Commission on Civil Rights. (2001). *Racial and ethnic tensions in American communities: Poverty, inequality, and discrimination Volume VII: The Mississippi Delta Report*. https://www.usccr.gov/files/pubs/msdelta/ch1.htm 

Wilson, Charles Reagan. (2004). *Mississippi Delta*. Southern Spaces. https://doi.org/10.18737/M7J59N
