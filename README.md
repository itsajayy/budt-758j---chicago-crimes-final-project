# Chicago Traffic Crashes Safety & Equity Analysis

## Overview

This project analyzes traffic crashes across Chicago to identify communities with disproportionately high severe crash risk. The analysis was completed for **BUDT758J: Enterprise Cloud Computing and Big Data**.

The project is framed from the perspective of a **Chicago Department of Transportation (CDOT) Safety Director** deciding where the city should invest its next safety dollar. Rather than only looking at total crash counts, the project focuses on crash severity, income inequality, nighttime risk, hit-and-run outcomes, and pedestrian/cyclist vulnerability.

The central question is:

**Where should limited safety investments go to reduce severe crashes most equitably and effectively across Chicago communities?**

## Business Problem

Traffic crashes remain a major public safety issue in Chicago. Because transportation safety budgets are limited, the city must prioritize communities where safety investments can produce the greatest impact.

A simple count of total crashes is not enough because some communities may have fewer crashes overall but a higher percentage of severe outcomes. This project therefore focuses on severe crash risk and equity by combining crash data with community-level demographic data.

## Project Objective

The objective of this project was to identify Chicago communities and crash conditions where severe crash harm is most concentrated.

The analysis focused on four main questions:

1. Does income play a role in severe crash outcomes?
2. Does income play a role in nighttime severe crashes?
3. Does income play a role in severe hit-and-run crashes?
4. Are pedestrians and cyclists at greater risk in lower-income communities?

## Data Sources

This project used public data accessed through APIs.

### Chicago Traffic Crash Data

Three traffic crash tables were retrieved from the Chicago Data Portal using the Socrata API:

* **Crashes table**

  * 1,046,569 rows
  * Dataset ID: `85ca-t3if`

* **People table**

  * 2,297,078 rows
  * Dataset ID: `u6pd-qa9d`

* **Vehicles table**

  * 2,133,834 rows
  * Dataset ID: `68nd-jvt3`

These tables were joined using the shared `Crash Record ID`.

### Census Data

Tract-level demographic data for Cook County came from the **U.S. Census Bureau ACS 5-Year Estimates API**, 2023 vintage.

Variables included:

* Median household income
* Total population
* Race and ethnicity composition
* Household vehicle access

### Geographic Data

Chicago’s 77 community area boundary polygons were pulled as GeoJSON from the Chicago Data Portal.

## Final Analysis Dataset

After filtering and cleaning, the final dataset contained:

```text
870,344 crashes from 2018–2025
```

Key summary statistics:

* 1.83% of crashes resulted in fatal or incapacitating injury
* 4.39% of crashes involved a pedestrian or cyclist
* Approximately 85% of crashes produced no recorded injury
* Median household income across community areas ranged from roughly $19,000 to $158,000

## Data Cleaning

Several cleaning steps were applied before analysis:

* Removed records before 2018 because of incomplete E-Crash system coverage
* Removed partial-year 2026 data
* Excluded approximately 8,100 crash records with null or placeholder coordinates
* Removed 4 zero-population census tracts
* Preserved 15 census tracts with missing-income placeholders as `NaN`
* Dropped 362 crashes that fell outside Chicago community area boundaries after the spatial join

## Methodology

The main technical method used in this project was **geospatial joining**.

Crash latitude and longitude coordinates were converted into geographic points and spatially joined to Chicago’s 77 community areas using **GeoPandas**. This allowed every valid crash record to be assigned to a Chicago neighborhood.

Tract-level census data was then aggregated to the community-area level:

* Counts were summed
* Median household income was calculated as a population-weighted mean
* Percentages were recomputed from summed numerators and denominators

Because Chicago does not publish traffic volume data at the community-area level, most findings use crash-conditional rates instead of traffic-volume-normalized rates.

## Validation

The spatial matching process was validated in two ways:

1. A random sample of 10 crash records was manually checked against the Census Bureau Geocoder.
2. Aggregate crash counts were compared against published CDOT totals to confirm that filtering did not unintentionally remove large groups of records.

## Analysis 1: Income and Severe Crash Outcomes

The first analysis examined whether lower-income communities experienced higher severe crash percentages.

Severe crash percentage was calculated as:

```text
Severe Crash Percentage = Severe Crashes / Total Crashes
```

The chart on page 6, Figure 1 shows a negative relationship between average community income and severe crash percentage. Lower-income communities generally had severe crash percentages between approximately 2% and 3%, while many higher-income communities clustered closer to 1% to 2%.

### Key Insight

Lower-income communities experience disproportionately higher severe crash percentages. This suggests that severe crash risk is correlated with economic disadvantage and should be considered when prioritizing traffic safety investments.

## Analysis 2: Income and Nighttime Severe Crashes

The second analysis examined whether nighttime crash severity was also associated with income.

Crashes were treated as nighttime crashes when the lighting condition was:

* `Darkness`
* `Darkness, Lighted Road`

Nighttime crashes represented:

```text
38.1% of all severe crashes citywide
```

The analysis used nighttime severe crashes per 10,000 residents and grouped communities into income quartiles.

### Key Results

The lowest-income quartile averaged:

```text
43.52 nighttime severe crashes per 10,000 residents
```

The highest-income quartile averaged:

```text
18.12 nighttime severe crashes per 10,000 residents
```

This means the lowest-income quartile had a nighttime severe crash rate approximately **2.4 times** higher than the highest-income quartile.

The chart on page 7, Figure 3 shows that nighttime severe crash rates roughly double in the lowest-income quartile compared with higher-income quartiles.

### Key Insight

Nighttime crash risk is not evenly distributed. Lower-income communities, especially on the South and West Sides, experience a much higher burden of nighttime severe crashes.

## Analysis 3: Income and Hit-and-Run Severe Crashes

The third analysis examined whether severe crash hit-and-run rates vary by community income.

Hit-and-run rate was calculated as:

```text
Hit-and-Run Rate = Hit-and-Run Severe Crashes / Total Severe Crashes
```

The chart on page 7, Figure 4 shows a clear negative relationship between community income and severe-crash hit-and-run rate.

### Key Results

* Lowest-income quartile: 28% of severe-crash drivers fled the scene
* Highest-income quartile: 18% of severe-crash drivers fled the scene

The map on page 8, Figure 5 shows that the highest hit-and-run severe crash rates are concentrated on the South and West Sides. West Garfield Park, West Englewood, and Englewood all had hit-and-run rates above 30%.

### Key Insight

The equity issue extends beyond crash occurrence and severity. In lower-income communities, severe crashes are more likely to become hit-and-run incidents, increasing harm and reducing accountability.

## Analysis 4: Pedestrian and Cyclist Risk

The final analysis examined whether pedestrians and cyclists face greater severe injury risk in lower-income communities.

Although severe crashes citywide fell roughly 30% between 2018 and 2025, the share of severe crashes involving pedestrians and cyclists increased from 35% in 2018 to 37% in 2025.

### Key Results

When a pedestrian or cyclist is hit in the lowest-income communities, the crash is:

```text
70% more likely to result in severe injury
```

Compared with the highest-income communities:

```text
Lowest-income communities: 19%
Highest-income communities: 11%
```

The pattern also holds separately:

* Pedestrians are 44% more likely to be severely injured in low-income communities
* Cyclists are 56% more likely to be severely injured in low-income communities

### Key Insight

Vulnerable road users face higher injury severity in lower-income neighborhoods. This strengthens the case for targeted infrastructure investments such as safer crossings, protected bike lanes, and improved lighting.

## Key Findings

* Severe crash harm is not evenly distributed across Chicago.
* Lower-income communities consistently experience higher severe crash percentages.
* Nighttime severe crash rates are much higher in the lowest-income quartile.
* Severe hit-and-run rates are higher in lower-income communities.
* Pedestrians and cyclists are more vulnerable to severe injury in lower-income areas.
* West Garfield Park, Englewood, and West Englewood repeatedly appear as high-risk communities.
* South and West Side neighborhoods face overlapping safety and equity burdens.

## Recommendations

Based on the analysis, CDOT should prioritize safety investments in communities where severe crash risk and socioeconomic disadvantage overlap.

Recommended interventions include:

### 1. Improve Nighttime Visibility

Because nighttime crashes account for a disproportionate share of severe crashes, CDOT should invest in:

* Street lighting
* Reflective signage
* High-visibility crosswalks
* Better intersection illumination

### 2. Target High-Risk Communities

CDOT should prioritize investments in communities such as:

* West Garfield Park
* Englewood
* West Englewood
* Other South and West Side high-risk areas

### 3. Reduce Hit-and-Run Risk

Chicago should prioritize speed cameras, enforcement, and traffic calming in severe hit-and-run hotspots.

### 4. Protect Pedestrians and Cyclists

The city should expand:

* Protected bike lanes
* Safer crossings
* Longer pedestrian crossing times
* Traffic calming near high-crash intersections
* Road design improvements for vulnerable road users

## Tools & Technologies

* Python
* GeoPandas
* Pandas
* Socrata API
* U.S. Census API
* GeoJSON
* Spatial joins
* Data cleaning
* Geospatial analysis
* Equity analysis
* Data visualization
* Big data processing

## Limitations

The project has several limitations:

* Traffic volume data was not available at the community-area level.
* Crash rates could not be normalized by vehicle miles traveled or average daily traffic.
* The analysis uses crash-conditional rates rather than exposure-adjusted rates.
* Infrastructure variables such as speed cameras, red-light cameras, lighting, and bike lane coverage were not included.
* Some crash records with missing or invalid coordinates had to be excluded.
* Community-level aggregation may hide intersection-level variation.

## Future Improvements

Future analysis could include:

* Speed camera and red-light camera location data
* Intersection-level severe crash hotspot analysis
* Bike lane and crosswalk infrastructure coverage
* Lighting infrastructure data
* Traffic volume or vehicle miles traveled estimates
* Time-of-day analysis for pedestrian and cyclist crashes
* Before-and-after analysis of safety interventions
* Predictive modeling for severe crash risk

## Conclusion

This project shows that severe traffic crash harm in Chicago is closely tied to socioeconomic inequity. Lower-income communities experience higher severe crash percentages, higher nighttime severe crash rates, higher hit-and-run rates, and worse outcomes for pedestrians and cyclists.

The findings suggest that CDOT should prioritize investments in high-risk South and West Side communities, especially through nighttime visibility improvements, safer pedestrian and cyclist infrastructure, and targeted interventions in severe hit-and-run hotspots.
