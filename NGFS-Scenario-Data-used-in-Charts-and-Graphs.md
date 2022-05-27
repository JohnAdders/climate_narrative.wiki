This page provide further details on the NGFS databases used to support the CFRF on-line climate scenario analysis narrative tool and generate associated graphs.

## Transition Risk

Transition risks variables are based on NGFS Scenario Data:

  - IAM outputs V2.2 and 
  - NGFS_Scenario_Data_NIGEM_V2.0 databases

The IAM outputs V2.2 Database has been filtered for the following:

  - Model: GCAM5.3_NGFS, Message-GLOBIOM 1.1, REMIND-MAgPIE 2.1-4.2
  - Region: World
  - Data Periods: 2020, 2021, 2025, 2030, 2035, 2040, 2045, 2050, 2055, 2060, 2070, 2080, 2090, 2100

The NGFS_Scenario_Data_NIGEM_V2.0 database has been filtered for the following:

  - Region: World
  - Scenario: REMIND-MAgPIE 2.1-4.2
  - Data Periods: 2021, 2025, 2030, 2035, 2040, 2045, 2050

The databases have been cleaned to remove any duplicate variables across the three models used. 

  - The REMIND Model variables has been considered/used first. 
  - Any variables in the GCAM Model that are not covered in the REMIND Model have also been considered/used second. 
  - Any variables in the MESSAGE Model that are not covered in the REMIND and the GCAM Models have been considered/used third.

Note: The two data sets used have different starting periods: IAM (2020), NIGEM (2021). The 2020 data for the NIGEM database is unavailable and for many variables in the IAM database there is no data for 2021. In order to consolidate the data on a like-for-like basis the following assumptions are made:

  - We used NIGEM (2021) as a proxy to NIGEM (2020) 
  - Where IAM (2021) values are not available, a linear interpolation is applied using data from IAM (2020) and IAM (2025) - provided data in IAM (2020) is non-zero

Database Used: https://data.ene.iiasa.ac.at/ngfs/#/downloads

## Physical Risk

Physical risks variables are based on the Climate Impact Explorer Database. This has been filtered for the following:

  - Region: United Kingdom
  - Scenario: warming level, median

Note:  All physical variables are UK specific.  The Climate Impact Explorer Database only provides data for 3 scenarios (Net Zero 2050, Delayed Transition and Current Policies) as opposed to all 6 scenarios in the NGFS Scenario Database.

Database Used: http://climate-impact-explorer.climateanalytics.org/




