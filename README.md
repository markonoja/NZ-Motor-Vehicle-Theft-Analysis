
# New Zealand Motor Vehicle Theft Analysis

## Project Overview

This project explores motor vehicle theft patterns across New Zealand using Microsoft Excel, Power Query, Power Pivot and DAX.

The analysis identifies geographical concentrations, vehicle theft patterns and temporal trends to support evidence-based crime prevention strategies.

## Project Objectives

- Analyse motor vehicle theft trends over time.
- Identify regions with the highest recorded theft counts.
- Compare regional theft rates per 100,000 residents.
- Identify commonly stolen vehicle categories and model years.
- Develop actionable recommendations based on analytical findings.

## Data Source

New Zealand Police motor vehicle theft dataset.

The analysis integrates three CSV files:

- stolen_vehicles.csv
- make_details.csv
- locations.csv
- Original source: New Zealand Police
- Dataset provider: [Maven Analytics](https://mavenanalytics.io/data-playground/motor-vehicle-thefts)
- Data licence: Public Domain

## Tools and Technical Skills

- Microsoft Excel
- Power Query
- Power Pivot
- DAX measures
- Relational data modelling
- Data cleaning and transformation
- PivotTables and PivotCharts
- Interactive dashboard design
- Data storytelling
- Parameter-based data source management

## Analytical Workflow

1. Imported and cleaned the source datasets using Power Query.
2. Standardised inconsistent values and handled missing information.
3. Established relationships between datasets.
4. Developed a calendar table for temporal analysis.
5. Created DAX measures for key performance indicators.
6. Designed an interactive Excel dashboard.
7. Developed analytical insights and recommendations.

## Dashboard Preview

![Dashboard Preview](Images/Dashboard.png)

## Key Findings

- Auckland recorded the highest number of vehicle thefts, with 1,630 incidents.
- Gisborne recorded the highest theft rate among the regions displayed in the regional analysis, at 335.9 per 100,000 residents.
- The overall recorded theft rate was 88.6 per 100,000 residents.
- Stationwagons and saloons accounted for approximately 53% of recorded thefts.
- Recorded theft counts were concentrated among vehicles manufactured in the 2000s and 2010s.

## Recommendations

- Prioritise theft prevention resources in high-volume and high-rate regions.
- Target awareness campaigns towards owners of commonly stolen vehicle categories.
- Investigate temporal changes in theft counts while accounting for reporting-period completeness.
- Assess vehicle security characteristics and their potential relationship with theft patterns.

## Project Structure

    NZ-Motor-Vehicle-Theft-Analysis/
    ├── Data/
    │   ├── locations.csv
    │   ├── make_details.csv
    │   └── stolen_vehicles.csv
    ├── Images/
    ├── Capstone_Mark_EXCEL101_Analysis.xlsx
    └── README.md

## How to Use the Project

1. Download or clone this repository.
2. Open the Excel analysis workbook.
3. Navigate to Data > Queries & Connections.
4. Open the Power Query Editor.
5. Select the DataFolderPath parameter.
6. Update the parameter to the location of the downloaded Data folder.
7. Select Close & Load.
8. Click Data > Refresh All.

The parameter-based configuration allows users to update the data source location without individually modifying the source queries.

## Analytical Limitations

Theft rates are calculated using resident population rather than registered vehicle counts.

Recorded theft counts do not necessarily establish the probability of theft for individual vehicle categories.

Observed patterns should not be interpreted as causal relationships without further investigation.

## Acknowledgement

The original project was developed through a guided Excel data analytics tutorial by Freedom Oboh.

I subsequently revisited and refined the project to strengthen its analytical insights, recommendations, dashboard presentation and parameter-based data source management.

Additional analysis focused on comparing regional theft volumes with population-adjusted theft rates to support more informed decision-making.

## Author

Mark Onoja A.

Data Analytics | Monitoring & Evaluation | Reporting Automation | Data Visualisation

This project demonstrates the application of data analytics, data modelling and visualisation to real-world decision-making.
