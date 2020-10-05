## The following are datasets that are supported by the `teleconnect` package:

| Sector | Dataset | Reference | Usage | Year |
| -- | -- | -- | -- | -- |
| Energy | HIFLD - Electric Retail Service Territories ArcGIS Open Data | [1] | Count the number of utilities that are served by power plants within the city's watershed | 2019 |
| Energy | EIA Power Plant Data| [2] | Map plant ID to Utility IDs | 2010 and 2015 |
| Water | Nature Conservancy City Water Map | [3] | Count number of watersheds for each city and use the watersheds as spatial boundaries for city watershed teleconnections | 2016 |
| Water | UCS EW3 Energy-Water Database V1.3 | [4] | Count number of water dependent power plants within the watershed.  | 2008 |
| Water | National Anthropogenic Barrier Dataset (NABD) | [5] | Count number of flood control dams within the city’s watersheds | 2012 |
| Land | USDA Cropland Data Layer 2016 | [6] | Land classes per city zone | 2016 |
| Land | Development and Applications of a Comprehensive Land Use Classification and Map for the US | [7] | Count number of economic land use classes within the city’s watershed | 2013 |
| Land | FAO GCAM crop classes - GCAM data system v1.0 | [8] | Reclassify crop class raster to GCAM classes | 2018 |
| Land | GCAM v5.2 - Demeter | [9] | Count the number of irrigated vs rain-fed crops within the city’s watersheds | 2015 |
| Water | US Watershed Transfer Dataset | [10] | Count the number of transfers from one watershed to another. | 2020 |
| Land | USA Climate Regions | [11] | Count the number of climate regions that watershed reaches. | 2017 |
| Other | USA Census Population Data | [12] | Get population data for each city. | 2010 |
| Water | USGS HUC4 Dataset | [13] | Use HUC4 to connect to reach codes. | NA |
| Water | Urban Water Blueprint Dataset | [14] | Use watersheds, withdrawals, and city centroid shapefiles to conduct teleconnect analysis. | NA |
| Water | EPA Waste Flow Dataset | [15] | Calculate waste flow within watersheds. | 2012 |
| Other | US Population Raster | [16] | Calculate population within watershed. | 2010 |
 

## References

* [1] “Electric Retail Service Territories.” Homeland Infrastructure Foundation-Level Data (HIFLD), September 23, 2019. https://hifld-geoplatform.opendata.arcgis.com/datasets/c4fd0b01c2544a2f83440dab292f0980_0.
* [2] “U.S. Energy Information Administration - EIA - Independent Statistics and Analysis.” Form EIA-860 Detailed Data with Previous Form Data (EIA-860A/860B), 3 Sept. 2019, https://www.eia.gov/electricity/data/eia860/.
* [3] McDonald RI, Weber KF, Padowski J, Boucher T, Shemie D. 2016. Estimating watershed degradation over the last century and its impact on water-treatment costs for the world's large cities. Proceedings of the National Academy of Sciences 113: 9117-9122.
* [4] “The UCS EW3 Energy-Water Database V1.3.” The Union of Concerned Scientists, June 1, 2019. https://www.ucsusa.org/.
* [5] Ostroff, A., Daniel Wieferich, Arthur Cooper, Dana Infante, and USGS Aquatic GAP Program, 2013, 2012 National Anthropogenic Barrier Dataset (NABD): U.S. Geological Survey - Aquatic GAP Program: Denver, CO.
* [6] USDA National Agricultural Statistics Service Cropland Data Layer. 2016. Published crop-specific data layer [Online]. Available at http://nassgeodata.gmu.edu/CropScape/ (accessed 01Aug2019). USDA-NASS, Washington, DC.
* [7] Theobald DM (2014) Development and Applications of a Comprehensive Land Use Classification and Map for the US. PLoS ONE 9(4): e94628. https://doi.org/10.1371/journal.pone.0094628
* [8] Bond-Lamberty, B., Snyder, A., Dorheim, K., Horrowitz, R., Cui, R., et al. 2018, May 19. JGCRI/gcamdata: GCAM Data System Version 1.0 (Version v1.0). Zenodo. http://doi.org/10.5281/zenodo.1249932
* [9] Vernon, C., & Kim, S. (2019). GCAM Version 2 Reference Scenario with Water Constraints Downscaled with Demeter to 5-arcmin (Irrigated, Rain-fed) (Version v1.0.0) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.3563156
* [11] Kottek, M., J. Grieser, C. Beck, B. Rudolf, and F. Rubel, 2017: World Map of the Köppen-Geiger climate classification updated. Meteorol. Z., 15, 259-263. DOI: 10.1127/0941-2948/2006/0130.
* [13] USGS. Watershed Boundary Dataset. 2018. https://www.usgs.gov/core-science-systems/ngp/national-hydrography/access-national-hydrography-products.
* [12] United States Census Bureau / American FactFinder. “City Population” 2010 Census. U.S. Census Bureau, 2010.
* [14] McDonald, R.I. and D. Shemie, Urban Water Blueprint: Mapping
conservation solutions to the global water challenge. 2014, The Nature Conservancy: Washington, D.C. http://water.nature.org/waterblueprint/#/intro=true.
* [15] EPA. Clean Watersheds Needs Survey (CWNS). 2012. https://www.epa.gov/cwns/clean-watersheds-needs-survey-cwns-2012-report-and-data
* [16] Falcone, J.A., 2016, U.S. block-level population density rasters for 1990, 2000, and 2010: U.S. Geological Survey data release, http://dx.doi.org/10.5066/F74J0C6M.