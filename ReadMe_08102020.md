### 200810_data_completion-ADJUSTED_AIRPORTS

# Overview
This notebook analyzes severe convective wind events by integrating multiple datasets, including airport wind observations, SPC storm reports, soil moisture data, and damage report classifications. The workflow focuses on examining relationships between observed wind speeds, reported damage, and antecedent soil moisture conditions.

The analysis combines observational datasets with geospatial visualizations to explore how environmental conditions may influence treefall and storm damage patterns.

# Objectives
- Incorporate archival airport wind observations.
- Add and process wind gust measurements.
- Compare airport observations with SPC wind reports.
- Visualize wind events geographically.
- Integrate soil moisture datasets with storm reports.
- Classify storm damage reports using keyword categories.
- Compare wind, tornado, and hail reports for spatial overlap.
- Examine antecedent soil moisture conditions prior to storm events.
- Evaluate relationships between wind speed, damage reports, and soil moisture.

# Notebook Workflow
**1. Adding Archival Wind Data**

Historical airport wind observations are incorporated into the dataset to supplement storm report information.

**2. Adding Wind Gusts**

Wind gust measurements are processed and added to the analysis.

#### **Components:**
- METAR wind files
- Wind data processing
- Wind report visualization
- Wind speed visualization

**3. Soil Moisture Analysis**

Soil moisture datasets are prepared and mapped alongside severe weather reports.

#### **Components:**
- Surface soil moisture data preparation
- Soil moisture contour mapping
- Wind report overlays

**4. Damage Report Classification**
Damage descriptions are categorized using keywords.

Examples of categories:
- Tree damage
- Structural damage
- Utility damage
- Other impact categories

**5. Soil Moisture and Damage Relationships**

Damage categories are visualized over soil moisture fields to evaluate possible environmental influences on observed impacts.

**6. Storm Hazard Comparison**

Wind, tornado, and hail reports are compared to identify areas of overlap and potential reporting relationships.

**7. Antecedent Soil Moisture Analysis**

Soil moisture conditions are compared between:

- Event day
- One week prior
- Two weeks prior
Comparison maps are generated to assess how pre-existing soil moisture conditions differ from those observed during the event.

**8. Final Analysis**

The notebook concludes with an interpretive analysis of:

- Wind observations
- Damage reports
- Soil moisture patterns
- Hazard report overlap
  
# Data Sources

The notebook utilizes:

- Airport wind observations
- METAR data
- SPC severe weather reports
- Soil moisture datasets
- Geospatial boundary data
- Specific file paths and source locations should be verified within the notebook code.

# Required Python Packages

Typical dependencies include:

- pandas
- numpy
- matplotlib
- geopandas
- cartopy
- xarray
- netCDF4
- shapely
- scipy
*Additional packages may be required depending on the local environment.*

# Inputs

**Input datasets include:**

- Airport wind observations (Cloud Download in Notebook)
- METAR wind files (DVN, MLI, PIA..._08102020_METAR.csv)
- SPC wind reports (200810_rpts_wind.csv)
- SPC tornado reports (200810_rpts_torn.csv)
- SPC hail reports (200810_rpts_hail.csv)
- Soil moisture datasets (200810_NLDAS_data...contains day of event, week before event, and two weeks before event)

# Outputs

**The notebook generates:**

- Wind report maps
- Wind speed visualizations
- Soil moisture contour maps
- Damage classification maps
- Comparative soil moisture figures
- Hazard overlap analyses

# Research Application

This notebook supports analysis of how soil moisture conditions and observed wind speeds relate to reported storm impacts, particularly treefall and structural damage during severe convective wind events.

**Author Notes**

This workflow combines meteorological observations, environmental conditions, and damage reports to investigate relationships between antecedent soil moisture and severe wind impacts. Results should be interpreted within the limitations of storm-report completeness and observational coverage.
