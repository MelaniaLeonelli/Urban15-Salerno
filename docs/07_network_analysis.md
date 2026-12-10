# Urban15-Salerno — Pedestrian Network Analysis

## 1. Overview

The network analysis estimates walking accessibility to six urban service categories within 15 minutes using the validated OpenStreetMap pedestrian network, ISTAT 2021 population origins and the shared service destinations. It implements the routing model, evaluates the influence of network snapping and provides reusable inputs for subsequent demographic, comparative and location-allocation analyses.

The primary model uses nearest-edge access with virtual network nodes. Nearest-node access on the original weighted graph is retained as a sensitivity reference. The Euclidean accessibility model provides a common straight-line baseline.

Implementation: `notebooks/05_network_analysis.ipynb`.

## 2. Inputs and shared parameters

| Input | Role |
|---|---|
| `data/processed/network/salerno_walk_buffer1000_utm33n.graphml` | Validated extended pedestrian network |
| `data/processed/origins.gpkg` | 1,067 population representative points |
| `data/processed/destinations.gpkg` | 397 destination points associated with 370 services |
| `outputs/tables/accessibility_euclidean.csv` | Preliminary cross-model consistency check |

| Parameter | Value |
|---|---|
| Projected CRS | EPSG:32633 |
| Walking speed | 4 km/h (4/3.6 m/s) |
| Accessibility threshold | 900 seconds, inclusive |
| Equivalent distance threshold | 1,000 m |
| Extended study area | ISTAT municipal boundary buffered by 1,000 m |
| Service categories | 6, equally weighted |
| Represented residents | 128,107 |
| Total ISTAT municipal population | 128,136 |

The 29 non-localizable residents remain in the municipal demographic reference but are not assigned to a spatial origin. All 1,067 inhabited, localizable origins and all 397 destinations are retained in both routing models. See `04_population_origins.md`, `05_osm_services.md` and `06_euclidean_accessibility.md` for the upstream datasets and shared methodology.

## 3. Weighted pedestrian graph

The original network is loaded from GraphML without a new OSM acquisition. It is a directed multigraph with 6,623 nodes and 17,894 directed edges. All connected components are retained.

For each edge, walking speed and travel time are stored as `walking_speed_kmh` and `travel_time`:

`travel_time = length / walking_speed_ms`

All original edge weights are finite and positive. The mean traversal time is 74.845 s and the median is 33.637 s. A total of 17,772 edges have traversal times at or below 900 s, and 122 exceed this threshold. Long edges are retained because accessibility is evaluated from cumulative path costs, not by removing individual edges.

Dijkstra is first tested on a synthetic directed multigraph with parallel edges. A subsequent illustrative experiment on the actual network produces a 25-node, 24-edge shortest path. Its Euclidean distance is 749.606 m (11.244 min), while its network distance is 1,269.709 m (19.046 min), with a detour factor of 1.6938. This experiment concerns two network nodes, not a population-to-service accessibility estimate.

## 4. Network access and snapping diagnostics

Population origins and service destinations are first associated with their nearest network nodes in the projected CRS. Their straight-line connector distances and corresponding walking times are retained; original point geometries are not moved.

Input compatibility and snapping distance/time consistency are checked. Exploratory thresholds of 50, 100, 150, 200 and 300 m are used for diagnostics, not exclusion.

| Nearest-node diagnostic | Origins | Destinations |
|---|---:|---:|
| Points | 1,067 | 397 |
| Mean distance (m) | 41.838 | 36.460 |
| Median distance (m) | 30.765 | 30.303 |
| 95th percentile (m) | 107.111 | 92.570 |
| Maximum distance (m) | 507.473 | 276.848 |
| Points beyond 100 m | 63 | 17 |

The 63 origins beyond 100 m represent 7,273 residents. Six origins (1,058 residents) and thirteen destinations are associated with secondary components. No origin or destination is associated with an isolated node.

Nearest-edge diagnostics reveal that points can be close to a network line while being far from existing nodes, especially on long simplified edges.

| Connector distance | Origins: node | Origins: edge | Destinations: node | Destinations: edge |
|---|---:|---:|---:|---:|
| Mean (m) | 41.838 | 20.375 | 36.460 | 20.960 |
| Median (m) | 30.765 | 16.666 | 30.303 | 16.651 |
| 95th percentile (m) | 107.111 | 47.813 | 92.570 | 63.900 |
| Maximum (m) | 507.473 | 206.269 | 276.848 | 132.826 |

Shorter geometric connectors are not equivalent to shorter complete routes. The edge-based model is chosen because it represents intermediate access positions rather than requiring access at existing endpoints.

## 5. Augmented routing graph

### 5.1 Linear referencing and directed edge matching

Each point is projected onto its nearest edge and assigned a normalized linear position between 0 and 1. The edge geometry is oriented consistently with its directed endpoints. Matching reverse edges are identified using reversed geometry and matching OSM way identifiers. For each of the 1,464 points, exactly two corresponding directed edges are identified (2,928 access records). Nine points are associated with self-loop edges. Three origins and three destinations change weak component relative to nearest-node snapping.

A canonical edge direction is selected for each physical edge pair. Reverse positions use the complementary fraction `1 - fraction`. The implementation is tailored to the paired directed edges verified for this dataset; a different network with unmatched or one-way edges would require adapting the preparation procedure.

### 5.2 Virtual nodes and edge subdivision

Access positions at existing endpoints reuse the existing node. Coincident internal positions on the same physical edge share a virtual node. New virtual nodes receive negative integer identifiers.

For each affected pair, both directed edges are split at the ordered access positions using Shapely linear substrings. The original edge length and travel time are apportioned by normalized geometry fractions, preserving their sums. Segment attributes include `parent_u`, `parent_v`, `parent_key` and `is_split_segment` for traceability. The original weighted graph is preserved separately.

| Property | Weighted graph | Augmented graph |
|---|---:|---:|
| Nodes | 6,623 | 7,995 |
| Directed edges | 17,894 | 20,638 |
| Weak components | 42 | 42 |
| Strong components | 42 | 42 |
| Isolated nodes | 5 | 5 |

A total of 1,372 virtual nodes are created. The 1,122 physical edge pairs requiring subdivision correspond to 2,244 original directed edges, replaced by 4,988 directed segments. There are 1,374 virtual access associations and 90 associations to original nodes; some points share virtual nodes.

### 5.3 Validation

All 2,244 subdivided original edges pass individual length and cost conservation checks. Maximum absolute length and time errors are approximately 2.27e-13 m and 2.27e-13 s. Fourteen routing graph validation checks pass, including original node/component preservation, isolated node preservation, positive weights and segment endpoint consistency (maximum endpoint error 0 m).

The illustrative shortest path retains its original travel time of 1,142.738528 s after subdivision, with the path increasing from 25 to 27 nodes. Three additional single-source comparisons cover 19,368 costs to original nodes; the maximum error is approximately 5.46e-12 s. These are experimental checks, not an exhaustive comparison of all original node pairs.

## 6. Network accessibility algorithm

For origin i and destination j, total estimated walking time is:

`T(i,j) = connector_time(i) + shortest_path_time(node_i,node_j) + connector_time(j)`

For each origin-category pair, the minimum is taken over all destinations in the category, including alternative entrances to the same service. At constant speed, the minimum distance is recovered as `minimum_time * walking_speed_ms`.

### 6.1 Reverse graph and super-source

For each category, a temporary reversed copy of the directed routing graph is created. A super-source is connected to a separate artificial node for each destination at zero cost. Each artificial destination node is then connected to its network access node with its own connector time. A single-source Dijkstra search from the super-source produces the minimum combined network and destination connector cost for every reachable node. The origin connector cost is subsequently added.

The destination identity is recovered from the path through the artificial destination node. Separate artificial nodes distinguish destinations that share a network node. Where several destinations are equally optimal, one is retained; the validation accepts any equal-cost optimum.

This method is equivalent to multi-source Dijkstra with destination-specific initial costs and requires six searches for the six categories, rather than one per origin-destination pair. No time cutoff is used because finite costs beyond 900 s must be retained. The temporary super-source and destination nodes are not exported as part of the routing network.

### 6.2 Shared output schema

The main accessibility table is in long format, with 6,402 rows and the same nine columns as the Euclidean baseline:

| Attribute | Meaning |
|---|---|
| `section_id` | Census section identifier |
| `category` | Service category |
| `population` | Residents represented by the origin |
| `min_distance_m` | Minimum modelled route length including both connectors |
| `min_time_s` | Minimum modelled walking time including both connectors |
| `reachable_15min` | Inclusive threshold indicator |
| `evaluation_status` | Evaluation state |
| `service_id` | Selected service |
| `destination_id` | Selected destination |

The unique comparison key is (`section_id`, `category`). Population is repeated across six categories and must not be summed directly to estimate the number of unique residents.

Evaluation states are `reachable` (finite time <= 900 s), `beyond_threshold` (finite time > 900 s), `unreachable` (no path in the model), and `not_evaluable` (missing or unreliable evaluation). In the current implementation all numerically valid associations are retained: no `not_evaluable` rows occur. Unreachable rows have `False` in `reachable_15min` and missing distances, times and selected IDs. Missing or unreliable input cases would require explicit additional handling rather than being automatically labelled unreachable.

### 6.3 Independent routing validation

The optimized algorithm is compared with forward single-source Dijkstra on 35 origins, including a reproducible random sample, long connector cases, changed components, unreachable cases and initial examples. All destination costs are explicitly evaluated in the reference implementation.

All 210 tested origin-category combinations agree in evaluation status and minimum cost and have an optimal destination (or appropriate missing IDs for unreachable cases). Maximum absolute time error is approximately 1.82e-12 s. The sample is not an exhaustive validation of all 6,402 combinations.

## 7. Main accessibility results

| Category | Reachable | Beyond threshold | Unreachable | Served population | Population coverage (%) |
|---|---:|---:|---:|---:|---:|
| supermarkets | 837 | 227 | 3 | 100,980 | 78.8247 |
| pharmacies | 835 | 229 | 3 | 95,364 | 74.4409 |
| schools | 677 | 387 | 3 | 81,222 | 63.4017 |
| green_areas | 885 | 180 | 2 | 105,869 | 82.6411 |
| public_transport | 899 | 165 | 3 | 104,832 | 81.8316 |
| sports | 925 | 139 | 3 | 113,872 | 88.8882 |
| Total combinations | 5,058 | 1,327 | 17 | — | — |

Population coverage is calculated using the 128,107 represented residents. The primary model has 5,058 reachable combinations (79.0066% of the 6,402 combinations); this is not a percentage of the unique population. Three origins (199 residents) have at least one unreachable category; two of these origins (190 residents) have no route to any selected service category. These are connectivity outcomes of the model, not verified real-world isolation.

## 8. Snapping sensitivity analysis

Both routing models use identical origins, destinations, speed, threshold, categories and routing algorithm, with connector costs included. They differ in their method of network access and associated graph subdivision.

| State | Nearest-node | Nearest-edge |
|---|---:|---:|
| reachable | 4,989 | 5,058 |
| beyond_threshold | 1,379 | 1,327 |
| unreachable | 34 | 17 |
| not_evaluable | 0 | 0 |

The transition matrix shows 188 changes of evaluation status. Of these, 185 change threshold-based reachability: 127 combinations become reachable and 58 cease to be reachable, for a net increase of 69. Of the 34 initially unreachable combinations, 14 become reachable, three become beyond threshold and 17 remain unreachable.

| Score change (edge vs node) | Origins | Residents |
|---|---:|---:|
| Increased | 83 | 11,214 |
| Unchanged | 945 | 110,445 |
| Decreased | 39 | 6,448 |
| Total | 1,067 | 128,107 |

The population-weighted accessibility index is the population-weighted mean of the number of reachable categories divided by six, expressed as a percentage. It is 76.9482% for nearest-node and 78.3380% for nearest-edge (difference approximately +1.39 percentage points). These values do not express the percentage of residents reaching all six categories.

For example, origin `651160000001` (514 residents) changes from a secondary component without destinations to the main component. Its score increases from zero to four. This illustrates the sensitivity of the model to network access representation; it does not demonstrate a real-world infrastructure improvement.

## 9. Preliminary consistency with the Euclidean model

All 6,402 origin-category keys match the shared Euclidean table, with matching population values. No network-only reachable combination occurs. Among the 6,385 finite network results, no minimum network distance is shorter than its Euclidean counterpart; the minimum observed distance difference is 0.844227 m.

| Indicator | Euclidean | Primary network model |
|---|---:|---:|
| Reachable combinations | 5,660 | 5,058 |
| Population-weighted index | 88.1362% | 78.3380% |

There are 602 combinations reachable only in the Euclidean model and the weighted index decreases by approximately 9.80 percentage points. Detailed demographic, spatial and comparative assessment is reserved for subsequent analyses.

## 10. Exported results

### 10.1 Network and spatial datasets

Directory: `data/processed/network/`.

| File | Contents |
|---|---|
| `weighted_walking_network.graphml` | Original weighted directed multigraph |
| `pedestrian_routing_network.graphml` | Augmented directed multigraph |
| `pedestrian_routing_network.gpkg` | Routing nodes and directed edges (`nodes`, `edges`) |
| `routing_access_points.gpkg` | Original points and routing associations (`origins_routing`, `destinations_routing`) |

The access point layers preserve the original geometries and include `routing_node_id`, `connector_distance_m`, `connector_time_s`, `routing_x`, `routing_y`, `is_virtual` and `routing_component_id`. Routing node coordinates represent the network access location, not the original point position. The GraphML files can be reloaded for subsequent analyses without reconstructing the network or virtual nodes. Custom numeric and Boolean attributes must be parsed appropriately when loading.

### 10.2 Tabular datasets

Directory: `outputs/tables/`. CSV files are written in UTF-8 without rounding numerical values for export.

| File | Rows | Columns |
|---|---:|---:|
| `accessibility_network.csv` | 6,402 | 9 |
| `accessibility_nearest_node.csv` | 6,402 | 9 |
| `snapping_sensitivity_comparison.csv` | 6,402 | 19 |
| `snapping_sensitivity_categories.csv` | 6 | 11 |
| `snapping_sensitivity_transitions.csv` | 4 | 5 |
| `snapping_sensitivity_scores.csv` | 1,067 | 5 |

### 10.3 Export validation

The notebook reloads both GraphML files (14 checks), the four GeoPackage layers (11 checks), and both nine-column accessibility CSV tables (two full table equality checks within numerical tolerance). These 27 final checks pass in the recorded execution. The remaining four sensitivity CSV files are exported and their dimensions and file sizes reported; they are not independently compared after reload in this notebook. The spatial export checks cover feature counts, identifiers, population, geometry validity, CRS and routing node references, rather than exhaustive attribute equality.

## 11. Limitations

- Both snapping approaches use straight-line connectors. They do not prove that a person can legally or physically access the network at the selected location or cross any intervening barriers.
- Representative census points do not capture household-level population distribution. Some service points are representative locations rather than verified entrances.
- Constant walking speed excludes slope, crossing delays, surface conditions and mobility differences.
- OpenStreetMap network completeness, pedestrian access tagging and service availability are not independently verified. Disconnected components may reflect actual restrictions or data omissions.
- The 1,000 m study-area buffer mitigates boundary effects for the threshold; distances beyond it are conditional on the acquired graph and destinations. No global nearest-service guarantee is provided.
- Original OSMnx edge costs are apportioned using projected geometric fractions. This preserves edge costs but assumes proportional travel cost along each simplified edge.
- Edge matching is verified for the current network. Geometrically tied nearest edges or destinations may have multiple valid candidates; a different input ordering or software version may alter the chosen identity in a tie.
- ISTAT demographic data refer to 2021. OSM service/network processing occurs later; the exact cached OSM snapshot date is not independently established.
- Equal category weighting and the planned priority score range of 0–2 are project-specific methodological choices.

## 12. Reproducibility and next steps

The recorded notebook execution uses Python 3.12.10 and the project environment. Inputs must exist at the shared repository paths. Execute the notebook sequentially from a fresh kernel to rebuild and validate its outputs. Subsequent notebooks should load the exported routing graph and access layers rather than repeat the virtual-node construction.

The next phases will derive demographic summaries and accessibility classes, evaluate spatial coverage and isochrones, compare the network model with the Euclidean baseline and investigate candidate service locations through location-allocation analysis. These phases are outside the scope of notebook 05.

## 13. Data sources

- ISTAT — 2021 census demographic and territorial data.
- OpenStreetMap contributors — pedestrian network, service locations and mapped entrances.
- Urban15-Salerno project — validated network, shared origins and destinations, and derived accessibility models.

OpenStreetMap data attribution: © OpenStreetMap contributors.
