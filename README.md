# NYC_HPD_Violations_Investigation
Contains the code and data post-pipeline for my NYC HPD Violations investigation, completed as part of CSC 84040: Data Mining. 

The hpd_violations_investigation.ipynb file contains all of the code cleaning and analysis used in the HPD Violations paper. 

This code needs six publicly available datasets:
- Housing Maintenance Code Violations https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Violations/wvxf-dwi5/about_data
- DOB Violations https://data.cityofnewyork.us/Housing-Development/DOB-Violations/3h2n-5cm9/about_data
- DOB Safety Violations https://data.cityofnewyork.us/Housing-Development/DOB-Safety-Violations/855j-jady/about_data
- DOB ECB Violations https://data.cityofnewyork.us/Housing-Development/DOB-ECB-Violations/6bgk-3dad/about_data
- Primary Land Use Tax Lot Output (PLUTO) https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-PLUTO-/64uk-42ks/about_data
- 2020 US Census data https://www.census.gov/programs-surveys/decennial-census/decade/2020/2020-census-results.html

The Jupyter Notebook contains code that reads each dataset from a \data folder in the same project folder. These lines of code can be modified to match your file naming convention for the six datasets.

Each section of the notebook produces and presents the data used in the paper. The code is intended to be run sequentially to follow the pipeline outlined in the paper. There is a .to_csv call to write to csv the finalized dataset after the data preparation pipeline is complete.

All required libraries are listed in import statements throughout the code and can be added with pip commands.

AI Use Statement (recreated here from the paper):
No AI was used in the writing of this paper. Occasional use
of Claude AI was used for three purposes during coding:
(1) to process large datasets and produce a set of lists used
in mapping values, (2) to save time for printing confusion
matrix results, and (3) to correct errors in human written
code used in merging datasets and producing charts. All
three instances are documented in comments in the experi-
ment code and are well within the 20% AI code maximum
requirements.
