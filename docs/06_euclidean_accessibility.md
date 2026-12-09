# Urban15-Salerno — Euclidean Accessibility Analysis

## 1. Overview

The Euclidean accessibility analysis evaluates the potential accessibility of essential urban services within the Municipality of Salerno according to the 15-minute city concept.

The analysis integrates ISTAT 2021 demographic and territorial data with service destinations derived from OpenStreetMap.

It provides a baseline for comparison with network-based accessibility analysis and supports the identification of underserved areas and potential locations for future urban services.

## 2. Objectives

- Calculate theoretical territorial coverage for each service category.
- Determine the nearest service destination for each population origin.
- Estimate the population served within 15 minutes.
- Analyze minimum distances and estimated walking times.
- Calculate a composite accessibility index.
- Identify underserved census sections.
- Produce reusable spatial datasets, statistical tables and thematic maps.
- Ensure comparability with network-based accessibility analysis.

## 3. Input Datasets

| Dataset | Description |
|---|---|
| origins.gpkg | 1,067 population origins |
| destinations.gpkg | 397 destination points associated with 370 services |
| salerno_boundary.gpkg | ISTAT municipal boundary |
| study_area_buffer1000.gpkg | Extended study area |
| census_areas.gpkg | 1,378 ISTAT census sections |

All spatial calculations are performed in EPSG:32633.

The municipal area is approximately 59.763769 km², while the extended study area is approximately 106.928710 km².

## 4. Demographic Reference

The total municipal population recorded in the ISTAT 2021 census dataset is 128,136 residents.

| Population category | Census sections | Residents |
|---|---:|---:|
| Evaluated | 1,067 | 128,107 |
| Uninhabited | 310 | 0 |
| Non-localizable fictitious section | 1 | 29 |
| Total | 1,378 | 128,136 |

Each inhabited and localizable census section is represented by an internal representative point.

The population associated with each origin is used as a demographic weight.

The 29 non-localizable residents are excluded from spatial accessibility calculations but retained in the demographic reference totals.

## 5. Accessibility Parameters

The Euclidean and network-based analyses adopt shared methodological parameters.

| Parameter | Value |
|---|---|
| Walking speed | 4 km/h |
| Walking speed in meters per second | 1.111111 m/s |
| Maximum travel time | 15 minutes |
| Time threshold | 900 seconds |
| Euclidean distance threshold | 1,000 meters |
| Threshold type | Inclusive |
| Service categories | 6 |
| Category weights | Equal |
| Weight per category | 1/6 |

A service destination is considered reachable when its estimated travel time is less than or equal to 900 seconds.

## 6. Service Categories

| Category | Services | Destinations |
|---|---:|---:|
| supermarkets | 34 | 34 |
| pharmacies | 19 | 19 |
| schools | 20 | 22 |
| green_areas | 90 | 115 |
| public_transport | 94 | 94 |
| sports | 113 | 113 |
| Total | 370 | 397 |

Some services are associated with multiple destination points representing mapped entrances.

The same destination dataset is used in both accessibility models.

## 7. Territorial Accessibility Analysis

### 7.1 Individual Destination Buffers

A buffer with a radius of 1,000 meters was generated around each of the 397 service destinations.

The buffer represents theoretical accessibility based on a constant walking speed and straight-line distance.

Circular geometries were approximated using 64 segments per quadrant.

All 397 resulting geometries were valid and non-empty.

The mean individual buffer area was approximately 3.141277 km².

### 7.2 Dissolve by Category

Individual destination buffers were dissolved according to their service category.

This operation produced six MultiPolygon geometries and removed overlapping areas within each category.

The Dissolve operation prevents multiple counting of overlapping coverage surfaces.

### 7.3 Intersection with the Municipal Boundary

The dissolved buffers were intersected with the municipal boundary.

This operation restricts territorial coverage calculations to the Municipality of Salerno while preserving the contribution of services located outside the administrative boundary.

### 7.4 Territorial Coverage Results

| Category | Covered area (km²) | Uncovered area (km²) | Coverage (%) |
|---|---:|---:|---:|
| Sports | 39.9599 | 19.8039 | 66.8630 |
| Supermarkets | 25.4798 | 34.2840 | 42.6341 |
| Public transport | 24.4225 | 35.3413 | 40.8651 |
| Green areas | 23.5828 | 36.1809 | 39.4601 |
| Schools | 19.9750 | 39.7887 | 33.4233 |
| Pharmacies | 15.6099 | 44.1538 | 26.1194 |

Sports facilities provide the highest theoretical territorial coverage, while pharmacies provide the lowest.

Territorial coverage does not directly represent population coverage because residents are not uniformly distributed across the municipality.

## 8. Euclidean Distance Analysis

### 8.1 Origin-Destination Distance Matrix

The coordinates of population origins and service destinations were extracted from their projected point geometries.

Pairwise Euclidean distances were calculated using the SciPy cdist function.

The Euclidean distance is defined as the square root of the sum of the squared differences between the X and Y coordinates of two points.

The resulting distance matrix contains:

- 1,067 rows.
- 397 columns.
- 423,599 pairwise distances.

The calculated distances were finite and non-negative.

| Indicator | Value |
|---|---:|
| Minimum pairwise distance | 3.29 m |
| Maximum pairwise distance | 12,743.50 m |
| Mean pairwise distance | 3,666.41 m |

The overall pairwise mean is a descriptive matrix statistic and should not be interpreted as the average distance residents must travel to their nearest service.

### 8.2 Nearest Destination Selection

For each population origin and service category, the destination with the minimum Euclidean distance was selected.

For services with multiple destination points, the closest destination contributes to the minimum-distance calculation.

In the event of identical minimum distances, the first destination in dataset order is selected.

Travel time is calculated by dividing distance in meters by walking speed in meters per second.

Numerical distances are used for accessibility classification to avoid inaccuracies introduced by polygonal buffer approximations.

### 8.3 Accessibility Classification

The shared accessibility evaluation statuses are:

- reachable: minimum estimated travel time within 900 seconds.
- beyond_threshold: minimum estimated travel time exceeding 900 seconds.
- unreachable: no available route in the network model.
- not_evaluable: missing or unreliable evaluation.

Only reachable and beyond_threshold occur in the validated Euclidean results.

| Evaluation status | Records |
|---|---:|
| reachable | 5,660 |
| beyond_threshold | 742 |
| unreachable | 0 |
| not_evaluable | 0 |
| Total | 6,402 |

These records represent origin-category combinations rather than individual residents.

## 9. Shared Accessibility Output Schema

The main output is organized in long format, with six records for each population origin.

The shared output contains the following columns:

| Attribute | Description |
|---|---|
| section_id | Unique census section identifier |
| category | Service category |
| population | Number of represented residents |
| min_distance_m | Minimum Euclidean distance |
| min_time_s | Minimum estimated travel time |
| reachable_15min | Boolean accessibility indicator |
| evaluation_status | Accessibility evaluation status |
| service_id | Selected service identifier |
| destination_id | Selected destination identifier |

The combination of section_id and category constitutes the unique comparison key.

The main output is saved as:

outputs/tables/accessibility_euclidean.csv

## 10. Population Accessibility Analysis

Population coverage is calculated by summing the number of residents represented by origins within the accessibility threshold for each category.

Population percentages are primarily calculated using the 128,107 evaluable residents.

Additional percentages relative to the total municipal population are preserved in the exported population summary.

### 10.1 Population Coverage Results

| Category | Served residents | Residents beyond threshold | Coverage (%) |
|---|---:|---:|---:|
| Sports | 124,721 | 3,386 | 97.3569 |
| Green areas | 116,838 | 11,269 | 91.2034 |
| Public transport | 115,358 | 12,749 | 90.0482 |
| Supermarkets | 114,052 | 14,055 | 89.0287 |
| Pharmacies | 108,376 | 19,731 | 84.5980 |
| Schools | 98,107 | 30,000 | 76.5821 |

Sports facilities provide the highest estimated population accessibility.

Schools provide the lowest estimated population accessibility, followed by pharmacies.

School accessibility is evaluated for the entire represented population rather than specifically for school-age residents.

## 11. Territorial and Population Coverage Comparison

Territorial and demographic indicators were integrated using an attribute join based on the category field.

| Category | Territorial coverage (%) | Population coverage (%) | Difference (percentage points) |
|---|---:|---:|---:|
| Sports | 66.8630 | 97.3569 | 30.4939 |
| Green areas | 39.4601 | 91.2034 | 51.7434 |
| Public transport | 40.8651 | 90.0482 | 49.1831 |
| Supermarkets | 42.6341 | 89.0287 | 46.3946 |
| Pharmacies | 26.1194 | 84.5980 | 58.4787 |
| Schools | 33.4233 | 76.5821 | 43.1588 |

Population coverage exceeds territorial coverage for all six categories.

This indicates that covered areas contain a disproportionately large share of the represented population.

The largest difference is observed for pharmacies, demonstrating the importance of integrating demographic information into spatial accessibility assessments.

## 12. Distance and Travel Time Statistics

Descriptive statistics were calculated for minimum origin-category distances, including minimum, maximum, mean, median, standard deviation and 90th percentile.

Population-weighted mean distances and travel times were also calculated.

| Category | Weighted mean distance (m) | Approximate weighted mean time (min) |
|---|---:|---:|
| Sports | 334.44 | 5.02 |
| Green areas | 393.18 | 5.90 |
| Public transport | 472.97 | 7.09 |
| Supermarkets | 500.61 | 7.51 |
| Pharmacies | 598.82 | 8.98 |
| Schools | 657.33 | 9.86 |

Population weighting accounts for the different numbers of residents associated with census section representative points.

The full descriptive statistics are preserved in euclidean_distance_statistics.csv.

## 13. Composite Accessibility Index

Each population origin receives one point for every service category reachable within 15 minutes.

All six categories have equal importance.

The accessibility score ranges from 0 to 6.

The normalized accessibility index is calculated by dividing the accessibility score by six.

The long-format accessibility table was transformed into wide format using a Pivot operation.

The resulting indicators were integrated with the population origins using an attribute join.

### 13.1 Overall Accessibility Indicators

| Indicator | Result |
|---|---:|
| Mean accessibility score | 5.3046 |
| Population-weighted accessibility score | 5.2882 |
| Mean accessibility index | 88.4099% |
| Population-weighted accessibility index | 88.1362% |

The population-weighted accessibility index represents the average proportion of reachable service categories across represented residents.

It does not represent the percentage of residents with complete accessibility.

### 13.2 Population Distribution by Accessibility Score

| Score | Origins | Population | Population (%) |
|---|---:|---:|---:|
| 0 | 35 | 3,251 | 2.5377 |
| 1 | 36 | 4,292 | 3.3503 |
| 2 | 11 | 1,504 | 1.1740 |
| 3 | 27 | 4,688 | 3.6594 |
| 4 | 38 | 4,798 | 3.7453 |
| 5 | 151 | 20,548 | 16.0397 |
| 6 | 769 | 89,026 | 69.4935 |
| Total | 1,067 | 128,107 | 100 |

According to the Euclidean model, 89,026 residents can potentially reach all six service categories within 15 minutes.

A total of 39,081 residents lack access to at least one service category within the threshold.

## 14. Underserved and Priority Areas

Five accessibility classes were defined for interpretation and decision-support purposes.

| Accessibility class | Score | Origins | Residents |
|---|---|---:|---:|
| No accessibility | 0 | 35 | 3,251 |
| Very low accessibility | 1–2 | 47 | 5,796 |
| Partial accessibility | 3–4 | 65 | 9,486 |
| High accessibility | 5 | 151 | 20,548 |
| Full accessibility | 6 | 769 | 89,026 |

Origins with an accessibility score between 0 and 2 were classified as priority areas for further investigation.

The priority criterion is a project-specific methodological choice rather than a universal accessibility standard.

The analysis identified:

- 82 priority census sections.
- 9,047 residents in priority sections.
- 7.0621% of the evaluable population in priority sections.

Missing service categories were also recorded for each population origin to support subsequent location-allocation analysis.

## 15. Spatial Integration with Census Sections

Accessibility indicators were transferred from population origins to the original ISTAT census polygons using a left attribute join.

The matching identifiers were SEZ21_ID and section_id.

All 1,378 census sections were preserved.

Three section evaluation statuses were maintained:

- evaluated
- uninhabited
- non_localizable

Accessibility scores remain missing for the 311 excluded sections.

Missing scores are not equivalent to a score of zero.

The accessibility value assigned to each polygon represents the result obtained at its representative point rather than the accessibility of every individual household.

## 16. Cartographic Products

Three principal cartographic products were generated:

1. Territorial accessibility coverage maps for all six service categories.
2. Composite Euclidean accessibility score map.
3. Priority underserved areas map.

The accessibility score map uses seven discrete color classes corresponding to scores from 0 to 6.

Uninhabited and non-localizable census sections are represented separately.

The priority areas map combines thematic polygon colors with population-proportional point symbols.

The maps indicate a general concentration of higher accessibility along the urban coastal area and lower accessibility in several inland areas.

The final location of potential interventions must be evaluated using additional spatial and network-based criteria.

## 17. Exported Results

### 17.1 Spatial Datasets

Stored in data/processed/.

| File | Features |
|---|---:|
| euclidean_destination_buffers.gpkg | 397 |
| euclidean_category_buffers.gpkg | 6 |
| euclidean_municipal_coverage.gpkg | 6 |
| euclidean_origins_accessibility.gpkg | 1,067 |
| euclidean_census_accessibility.gpkg | 1,378 |
| euclidean_priority_origins.gpkg | 82 |

All spatial datasets use EPSG:32633.

### 17.2 Tabular Results

Stored in outputs/tables/.

- accessibility_euclidean.csv
- euclidean_territorial_summary.csv
- euclidean_population_summary.csv
- euclidean_coverage_comparison.csv
- euclidean_distance_statistics.csv
- euclidean_score_distribution.csv
- euclidean_class_summary.csv
- euclidean_priority_areas.csv

All CSV files are exported using UTF-8 encoding.

### 17.3 Maps

Stored in outputs/maps/.

- euclidean_territorial_coverage.png
- euclidean_territorial_coverage.pdf
- euclidean_accessibility_score.png
- euclidean_accessibility_score.pdf
- euclidean_priority_areas.png
- euclidean_priority_areas.pdf

## 18. Quality Assurance

Quality controls were performed throughout the analysis.

The main validation stages included:

- 21 input dataset checks.
- Geometry validation after spatial operations.
- Coordinate and distance matrix validation.
- 20 accessibility dataset checks.
- Population consistency checks.
- Composite accessibility index validation.
- Census polygon integration validation.
- 67 final exported output checks.

All 67 final output checks were successfully passed.

The exported datasets were reloaded directly from disk to verify their readability, structure, geometry validity and selected attribute consistency.

The validation confirms technical consistency of the outputs but does not independently verify the completeness or real-world accuracy of the source data.

Cartographic file existence was verified; final visual layout inspection remains a separate task.

## 19. Methodological Limitations

The Euclidean accessibility model has several limitations.

### 19.1 Straight-Line Distance

Euclidean distances do not account for the actual pedestrian network, physical barriers, street connectivity or available crossings.

The model represents theoretical proximity rather than actual walking accessibility.

### 19.2 Constant Walking Speed

A constant walking speed of 4 km/h is assumed for all residents.

Individual mobility differences, age, physical conditions and pedestrian preferences are not considered.

### 19.3 Terrain and Elevation

Slope and elevation are not included in the Euclidean model.

This limitation is particularly relevant for the inland and hilly areas of Salerno.

### 19.4 Population Representation

Each inhabited census section is represented by a single internal point.

The actual spatial distribution of households within the section is unknown.

### 19.5 OpenStreetMap Data Quality

Service availability depends on OpenStreetMap completeness, tagging accuracy and the service selection criteria.

Missing access attributes do not guarantee public accessibility.

Some service destinations use representative points instead of verified entrances.

### 19.6 Service Capacity and Quality

The analysis does not consider opening hours, service capacity, quality, affordability or individual eligibility.

Public transport accessibility represents proximity to selected transport infrastructure rather than service frequency or connectivity.

### 19.7 Temporal Consistency

Demographic data refer to ISTAT 2021, while service data were acquired or processed in December 2026.

The exact snapshot date of OpenStreetMap data retrieved through the cache was not independently verified.

### 19.8 Extended Study Area

The 1,000-meter municipal buffer reduces boundary effects for the accessibility threshold.

However, distances beyond the threshold refer only to destinations included in the acquired dataset and may not identify the nearest service outside the extended study area.

### 19.9 Equal Category Weights

All service categories contribute equally to the composite accessibility index.

Alternative weights may produce different results and could be investigated through sensitivity analysis.

### 19.10 Priority Classification

The priority threshold of 0–2 reachable categories is a methodological choice intended to identify particularly underserved origins.

It does not constitute a universal standard or a definitive investment recommendation.

## 20. Conclusions and Next Steps

The Euclidean accessibility analysis provides a theoretical baseline for evaluating the 15-minute city concept in Salerno.

The results indicate that:

- 69.49% of the evaluable population can potentially reach all six selected service categories.
- The population-weighted accessibility index is 88.14%.
- Schools and pharmacies exhibit the lowest population coverage among the selected categories.
- 82 census sections, representing 9,047 residents, have been identified as priority areas.
- Territorial coverage alone is insufficient to evaluate population accessibility.

The next project phase will compare these results with network-based accessibility analysis using the shared origins, destinations, parameters and output schema.

The comparison will investigate differences between straight-line proximity and pedestrian network accessibility.

The integrated results will support the identification of underserved areas and the simulation of potential new service locations.

## 21. Reproducibility

The complete Euclidean analysis is implemented in:

notebooks/04_euclidean_accessibility.ipynb

The analysis uses Python, GeoPandas, Pandas, NumPy, SciPy and Matplotlib.

All input datasets, shared parameters, intermediate calculations and exported outputs are organized within the Urban15-Salerno project repository.

Original input datasets are preserved.

## 22. Data Sources

- ISTAT — Census 2021 territorial and demographic datasets.
- OpenStreetMap contributors — Urban service locations and mapped entrances.
- Urban15-Salerno project — Derived population origins, selected destinations and accessibility indicators.

OpenStreetMap data attribution: © OpenStreetMap contributors.