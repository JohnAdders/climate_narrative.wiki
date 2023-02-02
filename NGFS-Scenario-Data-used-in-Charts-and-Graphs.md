This page provide further details on the NGFS databases used to support the CFRF on-line climate scenario analysis narrative tool and generate associated graphs.

## Transition Risk

Transition risks variables are based on NGFS Scenario Data:

  - IAM_data V3.4 
  - NiGEM_data V3.4

IAM_data V3.4 has been filtered for the following:

  - Model: GCAM5.3, MESSAGEix-GLOBIOM 1.1-M-R12, REMIND-MAgPIE 3.0-4.4
  - Region: World
  - Data Periods: 2020, 2021, 2022, 2025, 2030, 2035, 2040, 2045, 2050, 2055, 2060, 2070, 2080, 2090, 2100

NiGEM_data V3.4 has been filtered for the following:

  - Region: World
  - IAM input: REMIND-MAgPIE 3.0-4.4. (No IAM input for |Acute physical GDP variable)
  - Data Periods: 2022, 2025, 2030, 2035, 2040, 2045, 2050
  - NiGEM Variable suffix: highest level of aggregation (i.e. "|Combined" for Orderly and Hothouse and  
    "|Combined plus business confidence" for Disorderly); for the GDP variable "|Chronic physical" and 
    "|Transition" has been used as well as "|Acute physical" where available. 

The databases have been cleaned to remove any duplicate variables across the three models used. 

  - The REMIND Model variables has been considered/used first. 
  - Any variables in the GCAM Model that are not covered in the REMIND Model have also been considered/used 
    second. 
  - Any variables in the MESSAGE Model that are not covered in the REMIND and the GCAM Models have been 
    considered/used third.

Note: The two data sets used have different starting periods: IAM (2020), NIGEM (2022). The 2020 data for the NIGEM database is unavailable and for many variables in the IAM database there is no data for 2021 and 2022. In order to consolidate the data on a like-for-like basis the following assumptions are made:

  - We used NIGEM (2022) as a proxy to NIGEM (2020 and 2021) 
  - To deal with some missing values for 2022 and 2021 in some IAM variables: Linear interpolation used where 
    we have non-zero 2020 and 2025 values; Where we have a zero 2020 value, 2021 and 2022 are set to 0.

Database Used: https://data.ene.iiasa.ac.at/ngfs/#/downloads

## Physical Risk

Physical risks variables are based on the Climate Impact Explorer Database. This has been filtered for the following:

  - Region: United Kingdom
  - Scenario warming level: median

Note:  All physical variables are UK specific.  The Climate Impact Explorer Database only provides data for 3 scenarios (Net Zero 2050, Delayed Transition and Current Policies) as opposed to all 6 scenarios in the NGFS Scenario Database.

Database Used: http://climate-impact-explorer.climateanalytics.org/




