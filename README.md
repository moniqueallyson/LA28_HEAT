# Combating heat in LA for the Summer Olympics '28
### Final Project EDS 220: Analyzing the LA facilities' and urban area's surface temperature using Landsat Collection 2 Level-2


<p align="center">
 <img src="images/la_28.jpg" alt="LA Summer Olympics 2028" width="700">
</p>


## EDS 220's Final Project

This repository contains the materials for the [final project](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html#ref-wikipedia_la28_venues_2026) for [EDS 220: Working with Environmental Datasets](https://bren.ucsb.edu/courses/eds-220), a course that is part of the Master of [Environmental Data Science program](https://bren.ucsb.edu/masters-programs/master-environmental-data-science) completed at the Bren School of Environmental Science and Management.


## Purpose

In 2028, Los Angeles will be hosting the Summer Olympics from July 14 to July 30, during peak summer heat. The Olympics will occur at many venues scattered across the metropolitan area such as resident stadiums, arenas, and parks. A major concern is the heat affecting the athletes, workers, and audience members, potentially causing heat exhaustion or illness. Those in charge of hosting the Summer Olympics are preparing to combat the heat and are preparing on a large scale, such as ShadeLA which aims to provide shade around the venues but also heat-vulnerable neighborhoods.

This project is tasked to use the Landsat Collection 2 Level-2 surface temperature to answer the following questions:

- How many degrees above or below the urban area’s average each facility is, on the same date?
- Which LA28 facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole, and by how much?

## Highlights

The highlights for this workflow is:

- Create a GeoDataframe using `gpd.GeoDataFrame()`, implement a CRS and a geometry by creating points from longitude and latitude using `gpd.points_from_xy()`.
- Use `pystac_client.Client.open()` to open MPC data.
- When retrieving the surface temperature asset `lwir11`, drop the band dimension of the data using `squeeze()` and `drop_vars()`.
- Create a `for` loop, using the `buffer()` method for each facilities' average surface temperature within 500 meters of it.

The final map displays the average surface temperature difference from the LA urban for 19 permanent facilities that will host competition for the Los Angeles Summer Olympic in 2028.

## Repository Structure

The following is the structure of this repo:

```
la28_heat
├── LICENSE
├── README.md
├── data
|── images
└── la28_heat.ipynb
```

The notebook containing the workflow for the analysis lives inside the Jupyter notebook called `la28_heat.ipynb`. The data is on the local computer, but can be retrieved from their original site by following the instructions provided in the Data section.

## Data

1. **Landsat Collection 2 Level-2**: The Landsat data for this project was retrieved from [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) to analyze surface temperature in preparation of Los Angeles hosting the 2028 Summer Olympics and mitigating heat-related illness. Access by opening MPC data catalog using `pystac_client.Client.open()`.

2. Los Angeles urban area: The dataframe used to indicate the Los Angeles urban area to compare average temperatures is from the [Census Bureau’s 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341). Access the data by visiting the website, clicking under `Web Interface` and downloading the `urban area` zip file.

2. LA28 facilities: The CSV file contains the coordinates for the permanent facilities that will host the 2028 competitions. There are 19 locations in the Los Angeles area and was retrieved from the official [LA28 venue list](https://la28.org/en/games-plan/venues.html), cross-referenced with the venue statuses on Wikipedia. The data was given by the instructor as a csv file, but the facilities, their location, and purpose are on the official Summer Olympic website.


## References

Galaz García, C. (2026). Final Project. EDS 220: Working with Environmental Datasets, UC Santa Barbara. [available here](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html)

Microsoft planetary computer. (2024). Microsoft.Com. [available here](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). [Accessed: Nov. 30, 2026]

US Census Bureau. (2026, October 14). TIGER/line shapefiles. Census.Gov. [available here](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html). [Accessed: Nov. 30, 2026]

Venues. (2024). La28.Org. [available here](https://la28.org/en/games-plan/venues.html). [Accessed: Nov. 30, 2026]
