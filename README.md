# Los Angeles combats Heat in preparation for the Summer 2028 Olympics
### Final Project EDS 220: Using Landsat data to analyze each facility

<p align="center">
  <img src="images/la_28.jpg" alt="LA Summer Olympics 2028" width="700">
</p>

## Final Project

## About

In 2028, Los Angeles will be hosting the Summer Olympics from July to August, during peak summer heat. The Olympics will occur at many venues scattered across the metropolitan area such as resident stadiums, arenas, and parks. A major concern is the heat affecting the athletes, workers, and audience members, potentially causing heat exhaustion or illness. Those in charge of hosting the Summer Olympics are preparing to combat the heat and are preparing on a large scale, such as ShadeLA which aims to provide shade around the venues but also heat-vulnerable neighborhoods.

This project is tasked to use the Landsat surface temperature to answer the following questions:

- " How many degrees above or below the urban area’s average each facility is, on the same date?"
- "Which LA28 facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole, and by how much?"

## Highlights

-
-
-
-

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

The notebook containing the workflow for the analysis lives inside the jupytr notebook called `la28_ipynb`. The data is on the local computer, but can be retrieved from their original site.

## Data

1. **Landsat Collection 2 Level-2**: The Landsat data for this project was retrieved from [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) to analyze surface temperature in preparation of Los Angeles hosting the 2028 Summer Olympics and mitigating heat-=related illness. The following are the Landsat criteria:
- Surface temperature asset (lwir11)
- Pixels are 30 meters
- Resampled from the thermal sensor’s native 100 m resolution

2. Los Angeles urban area: The dataframe used to indicate the Los Angeles urban area to compare average temperatures is from the [Census Bureau’s 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341).  The name for the LA area is Los Angeles–Long Beach–Anaheim, CA and the Census defines urban areas as densely developed territory, therefore there are areas excluded from a county's boundary, such as:
- Mountains
- Deserts
- Ocean

2. LA28 facilities: The CSV file contains the coordinates for the permanent facilities that will host the 2028 competitions. There are 19 locations in the Los Angeles area and was retrieved from the official [LA28 venue list](https://la28.org/en/games-plan/venues.html), cross-referenced with the venue statuses on Wikipedia. It includes stadiums and arenas, such as the following:
- SoFi Stadium
- Crypto.com Arena
- the Rose Bowl
- Dodger Stadium
- and other permanent sites such as Riviera Country Club, Santa Anita Park and the Fairplex.

Though it leaves out all other temporary locations. water venues, and out-of-state venues.

## References

Microsoft planetary computer. (2024). Microsoft.Com. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov. 30, 2026]

US Census Bureau. (2026, October 14). TIGER/line shapefiles. Census.Gov. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Nov. 30, 2026]

Venues. (2024). La28.Org. https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 30, 2026]