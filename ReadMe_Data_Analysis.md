# Data_Analysis

## Overview
This project analyzes severe convective wind events across multiple Midwest derecho and severe wind cases by integrating storm reports, airport wind observations, soil moisture data, and demographic information. The workflow evaluates how environmental conditions, particularly antecedent soil moisture, may influence treefall occurrence and vegetation-related damage.

The analysis combines statistical methods, geospatial visualizations, and event-based comparisons to investigate relationships among wind speed, damage reports, soil moisture conditions, and population influences on storm reporting.

## Objectives
- Analyze severe convective wind events across multiple case studies.
- Compare treefall and non-treefall wind reports.
- Evaluate antecedent soil moisture conditions prior to each event.
- Examine relationships between wind speed and vegetation damage.
- Assess county-level reporting patterns.
- Investigate population influences on severe weather report frequency.
- Compare impacts among multiple derecho and severe convective wind events.
- Evaluate statistical relationships between environmental factors and reported damage.

## Workflow
### 1. Data Preparation

Multiple datasets are processed and standardized for analysis.

**Components:**
- SPC severe weather reports
- Airport wind observations
- NLDAS root-zone soil moisture data
- County population data
- Damage classification datasets
- 
### 2. Wind Report Analysis
Observed and reported wind speeds are examined across events.

**Components:**

- Wind speed distributions
- Mean wind calculations
- Maximum wind identification
- Inter-event comparisons

### 3. Soil Moisture Analysis
Root-zone soil moisture conditions are evaluated prior to and during each event.

**Components:**

- Soil moisture extraction
- Event-specific analyses
- Distribution comparisons
- Spatial visualization

### 4. Damage Classification
Storm reports are categorized using report descriptions.

**Categories:**

- Vegetation-related damage
- Structural damage
- Utility-related damage
- Other severe weather impacts

### 5. Treefall Analysis
Treefall and non-treefall reports are compared using environmental and meteorological variables.

**Components:**

- Wind speed comparisons
- Soil moisture comparisons
- Frequency distributions
- Event-specific analyses

### 6. Statistical Analysis
Statistical techniques are used to evaluate relationships among variables.

**Components:**

- Linear regression
- Negative binomial regression
- Correlation analysis
- Distribution testing

### 7. Inter-Event Comparison
Event characteristics are compared across all case studies.

**Components:**
- Report counts
- Wind speed statistics
- Vegetation damage frequencies
- Soil moisture characteristics

### 8. Visualization
Figures and graphics are generated to support interpretation of results.

**Outputs:**
- Distribution plots
- Regression figures
- Soil moisture maps
- Damage classification graphics
- Event comparison figures

## Case Studies
**The analysis includes the following severe convective wind events:**

- 29 June 2012 Derecho
- 10 August 2020 Derecho
- 29 June 2023 Severe Convective Wind Event
- 11 August 2026 Severe Convective Wind Event29 June 2012 Derecho

## Data Sources
**The project utilizes:**

- SPC Storm Reports
- ISD-Lite Airport Observations
- ASOS/METAR Observations
- NLDAS Noah Root-Zone Soil Moisture Data
- U.S. Census County Population Estimates
- Specific dataset locations and preprocessing steps are documented within the analysis workflow.

## Required Python Packages
**Typical dependencies include:**

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- statsmodels
- geopandas
- cartopy
- xarray
- netCDF4
- shapely
  
*Additional packages may be required depending on the local environment.*

## Inputs
**Input datasets may include:**

- SPC severe wind reports
- SPC tornado reports
- SPC hail reports
- Airport wind observations
- Root-zone soil moisture data
- County population datasets
- Geographic boundary files

## Outputs
**The analysis generates:**

- Wind speed distribution figures
- Treefall vs. non-treefall comparisons
- Soil moisture analyses
- Regression results
- Event comparison graphics
- Statistical summary tables
- Publication-ready figures

## Research Application
This project supports a master's capstone investigation of how antecedent soil moisture conditions and severe convective winds influence treefall occurrence and vegetation-related damage across multiple Midwest severe weather events.

The workflow combines meteorological observations, environmental datasets, and statistical methods to improve understanding of factors associated with storm-related vegetation damage and reporting variability.

### Author
*Kiara Roberson*
*M.S. Atmospheric Sciences*
*University of Illinois Urbana-Champaign*

## Repository Purpose
This repository contains analysis workflows, figures, and supporting materials developed for ATMS 596 Capstone Research.
