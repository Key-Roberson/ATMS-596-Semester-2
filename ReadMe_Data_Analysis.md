# ATMS 596 Semester 2 Data Analysis

This repository contains the exported data-analysis workflow for a master's capstone project examining severe convective wind reports, vegetation-related damage, wind speed, soil moisture, and county population across four case-study events.

The main file, `Data_Analysis.html`, is a static HTML export of a Jupyter notebook. It preserves the notebook's code, statistical output, tables, and figures for viewing in a web browser.

## Project focus

The analysis evaluates how reported wind damage varies across events and whether report frequency is associated with:

- Reported wind speed
- Root-zone soil moisture
- Vegetation or treefall classification
- County population
- Differences among the four case-study events

A central part of the workflow examines whether more populated counties generate more severe-weather reports after accounting for wind speed.

## Analyses included

The HTML notebook includes:

- Event-level summaries of report counts, wind speeds, and vegetation-damage percentages
- ANOVA and Kruskal-Wallis comparisons of wind-speed distributions
- County-level report summaries
- Ordinary least squares regression
- Poisson regression
- Negative binomial regression
- Population and wind-speed effect plots
- Point-biserial correlation
- Two-sample *t* tests
- Random forest feature importance
- Treefall versus non-treefall wind-speed distributions
- Treefall versus non-treefall soil-moisture distributions
- Event-specific and multi-event visualizations

## Repository contents

- `Data_Analysis.html` — Viewable export of the completed Jupyter notebook, including code, outputs, and figures
- `README.md` — Project overview and instructions

The analysis references CSV files with names such as:

- `df_mli_0629.csv`
- `df_mli_0623.csv`
- `df_mli_0811.csv`
- `df_domain_0629.csv`
- `df_domain_0810.csv`
- `df_domain_0623.csv`
- `df_domain_0811.csv`
- `County_Population.csv`
- `co-est2012-alldata.csv`

These source files are required only if the original notebook code will be rerun. They are not required to view the exported HTML file.

## How to view the analysis

1. Download or clone this repository.
2. Open `Data_Analysis.html` in a web browser.
3. Scroll through the file to review the code, output, statistical results, and figures.

GitHub may display the HTML file as source code instead of rendering the notebook. For the full formatted view, download the file and open it locally in a browser.

## Reproducing the workflow

`Data_Analysis.html` is an exported, read-only version of the analysis. To rerun or modify the workflow, use the original `.ipynb` notebook and place the required CSV files in the notebook's working directory.

The workflow uses the following Python libraries:

```text
pandas
numpy
matplotlib
seaborn
scipy
statsmodels
scikit-learn
```

A typical environment can be prepared with:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn jupyter
```

## Notes

- The HTML file contains saved outputs from the notebook at the time it was exported.
- File paths and dataframe names must remain consistent when rerunning the original notebook.
- Statistical results should be interpreted in the context of storm-report availability, population-related reporting differences, and the limitations of observational case studies.

## Author

Kiara Roberson  
ATMS 596 Capstone Project  
University of Illinois Urbana-Champaign

## License

This repository is intended for academic and educational use. Add a license file if you want to specify permissions for reuse, modification, or redistribution.
