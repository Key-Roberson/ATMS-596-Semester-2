# ATMS 596 Semester 2: Comparative Derecho Analysis

This repository contains notebooks and supporting datasets for a comparative analysis of four long-lived severe convective wind events affecting the Iowa-Illinois region. The project examines how wind speed, root-zone soil moisture, vegetation-damage reporting, and county population relate to the number and character of storm reports.

# Case Studies
- June 29, 2012
- August 10, 2020
- June 29, 2023
- August 11, 2026

The common analysis domain is approximately 93.0°W to 88.5°W and 40.0°N to 42.5°N.
# Research Questions
- How do wind speeds and soil-moisture conditions differ among the four events?
- Are vegetation- or tree-related damage reports associated with wetter root-zone soils or stronger winds?
- Do counties with larger populations generate more storm reports after accounting for wind speed?
- Are relationships consistent across events, or are they driven by individual case studies?
# Repository Contents
## Main analysis
`Data_Analysis.ipynb`: Combined four-event analysis, statistical comparisons, and figures.

`120629_data_completion-ADJUSTED_AIRPORTS.ipynb`: June 29, 2012 data preparation.

`200810_data_completion-ADJUSTED-AIRPORTS.ipynb`: August 10, 2020 data preparation.

`230629_data_completion-ADJUSTED-AIRPORTS.ipynb`: June 29, 2023 data preparation.

`260811_data_completion-ADJUSTED_AIRPORTS.ipynb`: August 11, 2026 data preparation.

Each data preparation file contains the preliminary work of filling in the missing values from the dataset, and creating and completing all datasets for analysis. Each dataset was then used to create figures to view and examine the data.

## Processed event datasets
`df_domain_0629.csv`

`df_domain_0810.csv`

`df_domain_0623.csv`

`df_domain_0811.csv`

`df_mli_0629.csv`

`df_mli_0623.csv`

`df_mli_0811.csv`

These files contain event reports and derived fields used in the analysis, including report location, county and state, airport assignment, wind observations, filled wind speed, and matched soil-moisture values where available.
# Storm reports
Files beginning with the event date and ending in `_rpts_wind.csv`, `_rpts_filtered_wind.csv`, `_rpts_hail.csv`, or `_rpts_torn.csv` contain event-specific severe-weather reports.
# Airport observations
Files beginning with `DVN_`, `MLI_`, or `PIA_` contain METAR observations for the corresponding station and event date.
# Soil moisture
`120629_NLDAS_data/`

`200810_NLDAS_data/`

`230629_NLDAS_data/`

`260811_NLDAS_data/`

Additional `.nc4` files used for NLDAS soil-moisture processing
The analysis uses surface and root-zone soil-moisture fields derived from NLDAS Noah data.
# Population
`County_Population.csv`: Recent county population estimates.

`co-est2012-alldata.csv`: County population estimates used for the 2012 case.

# Vegetation-Damage Classification
Report comments are classified with a common keyword method so the four events remain comparable. Categories include:
Tree

Limb/Branch

Wires/Lines

Pole

A binary `Treefall` indicator is then created, with `1` representing a report containing at least one vegetation- or infrastructure-damage keyword and `0` representing no matched keyword. Because the keyword list includes wires, lines, and poles, `Treefall` should be interpreted as a broad vegetation/infrastructure damage indicator unless those categories are analyzed separately.
# Analyses Included
The notebooks include:
Event-level descriptive statistics

Wind-report and vegetation-report comparisons

ANOVA and Kruskal-Wallis tests

County-level report summaries

Log-linear regression

Poisson regression

Negative binomial regression

Point-biserial correlation

Welch two-sample t-tests

Random forest feature importance

Soil-moisture and wind-speed distribution plots

Population, wind-speed, and report-count figures

Event comparison boxplots and multi-panel figures

# Python Environment
A conda environment is recommended because Cartopy and NetCDF dependencies are easier to manage with conda-forge.
```bash
conda create -n climate_env -c conda-forge \

python=3.10 pandas numpy scipy requests matplotlib seaborn \

cartopy xarray netcdf4 h5netcdf dask statsmodels \

scikit-learn jupyterlab ipykernel

conda activate climate_env

python -m ipykernel install --user \

  --name climate_env \

  --display-name "Python (climate_env)"

```
Select Python (climate_env) as the Jupyter kernel before running the notebooks.
# Running the Project
Clone the repository.

Create and activate `climate_env`.

Start JupyterLab from the repository directory.
Run each event-specific data-completion notebook if processed CSV files need to be rebuilt.
Open and run `Data_Analysis.ipynb` for the combined comparison and figures.
```bash
git clone https://github.com/Key-Roberson/ATMS-596-Semester-2.git

cd ATMS-596-Semester-2

jupyter lab

```
# Data and Reproducibility Notes
Keep the directory structure unchanged because several notebook cells use relative paths.

Large NLDAS `.nc4` files may exceed GitHub's regular file-size limits. If needed, store them with Git LFS or document an external download source instead of committing them directly.

Jupyter checkpoint files should not be tracked. A `.gitignore` entry such as `.ipynb_checkpoints/` is recommended.

Some statistical models use county-event observations rather than individual reports. Review the notebook headings and model formulas before interpreting coefficients.

A significant association between population and report count indicates a reporting relationship, not necessarily a causal increase in physical damage.

# Suggested Citation
If this repository is used in another project, cite the repository, the relevant notebook, and the original data providers used in the analysis.
### Author
Kiara Roberson  
Atmospheric Science, University of Illinois Urbana-Champaign
