## Data_Exploration_Part_2

# Overview
This notebook performs exploratory analysis of Storm Prediction Center (SPC) severe weather reports from multiple high-impact convective wind events. The workflow investigates storm-report characteristics, reported damage patterns, and wind-speed availability while identifying geographic hotspots of severe weather impacts.

A major focus is the classification of damage descriptions using keyword searches and the comparison of reports containing measured wind speeds versus reports with unknown wind speeds.

# Study Events
The notebook examines the following severe convective wind events:

- June 29, 2012 Derecho
- August 10, 2020 Midwest Derecho
- June 29, 2023 Severe Convective Wind Event
- August 11, 2026 Severe Convective Wind Event
Each event is analyzed using a consistent workflow to facilitate comparisons between cases.

# Objectives
- Explore SPC storm-report datasets for multiple wind events.
- Identify common damage descriptions within report comments.
- Categorize reports using keyword-based filtering.
- Compare reports with known and unknown wind speeds.
- Visualize geographic distributions of storm reports.
- Identify counties and locations with concentrated damage.
- Examine relationships between reported wind speeds and damage descriptions.
- Support later comparisons with environmental datasets such as soil moisture and population.

# Notebook Workflow
**1. Import and Quality Control**

The notebook imports SPC storm report datasets and verifies successful loading before analysis begins.

*Tasks include:*

- Dataset inspection
- Column review
- Report validation
- Preliminary quality checks

**2. Damage Keyword Analysis**

Storm report comments are searched for recurring damage-related terms.

*Example keyword categories include:*

- Tree damage
- Trees down
- Limb damage
- Branch damage
- Downed power lines
- Utility poles
- Wire damage

*The notebook calculates:*

- Number of reports containing keywords
- Percent occurrence of each keyword
- Co-occurrence of multiple damage types

**3. Wind-Speed Parsing**

Reports are divided into two categories:

#### **Known Wind Speeds**

Reports containing numeric wind measurements.

*Examples:*

- Measured gusts
- Estimated wind speeds reported numerically
  
#### **Unknown Wind Speeds**

*Reports containing:*

- UNK values
- Missing measurements
- Non-numeric wind descriptions

The separation allows evaluation of reporting differences across regions and events.

**4. Geographic Visualization**

The notebook generates maps showing the spatial distribution of reports.

*Visualizations include:*

- Known wind speed reports
- Unknown wind speed reports
- Combined report coverage

*Mapping tools include:*

- Folium
- Cartopy
- Geographic feature overlays

**5. Keyword-Based Filtering**

The notebook applies logical keyword searches to identify reports involving specific damage combinations.

*Examples include:*

- Tree damage AND power line damage
- Multiple infrastructure impacts
- Compound damage reports

These searches help isolate reports likely associated with substantial treefall or utility disruptions.

**6. County and Location Hotspot Analysis**

*Reports are grouped by:*

- State
- County
- Location

*The notebook identifies:*

- Most frequently impacted counties
- Most frequently reported locations
- Areas with concentrated severe weather reports

Both unfiltered and keyword-filtered hotspot analyses are performed.

**7. Event-to-Event Comparisons**

*Each event undergoes the same analytical workflow, allowing comparison of:*

- Report density
- Wind-speed availability
- Damage characteristics
- Geographic impact patterns

# Data Sources

**Primary source:**

NOAA Storm Prediction Center (SPC) Storm Reports

*Fields include:*

- Event date
- State
- County
- Latitude
- Longitude
- Wind speed
- Event comments
- Damage descriptions

**Required Python Packages**
- pandas
- numpy
- matplotlib
- seaborn
- geopandas
- cartopy
- folium
- shapely
- scipy

*Additional packages may be required depending on the local environment.*

# Inputs

*Typical inputs include:*

- SPC storm report CSV files (120629_rpts_wind.csv, 200810_rpts_filtered_wind.csv, 230629_rpts_wind.csv, 260811_rpts_filtered_wind.csv)
- Event-specific severe weather report datasets
- Geographic boundary files
- State and county shapefiles

# Outputs

*The notebook produces:*

- Keyword frequency tables
- Damage category summaries
- Known vs unknown wind-speed statistics
- County hotspot rankings
- State hotspot rankings
- Folium interactive maps
- Cartopy static maps
- Event comparison visualizations

# Research Application

This notebook serves as the exploratory analysis component of a broader severe-weather impact study. Results help identify patterns in storm reporting, damage descriptions, and geographic report concentrations that can later be compared with:

- Airport wind observations
- Soil moisture datasets
- Population distributions
- Treefall indicators
- Environmental vulnerability metrics

# Limitations
- SPC storm reports are not a complete record of impacts.
- Reporting practices vary by location and event.
- Wind-speed measurements are not available for every report.
- Damage descriptions may contain subjective language.
- Keyword classification may not capture all relevant impacts.

# Author Notes

The notebook is intended as a preliminary data-exploration and report-classification workflow supporting larger analyses of severe convective wind events and associated damage patterns. Emphasis is placed on identifying recurring damage signatures, understanding reporting variability, and locating areas of concentrated impacts.
