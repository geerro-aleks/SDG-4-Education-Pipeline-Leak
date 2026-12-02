# The Educational Pipeline Leak (SDG 4)

**Visualizing the impact of government expenditure on student retention and transition gaps**
CS ELEC 3C Data Analysis and Visualization, Final Course Project
Jyro Alexis E. Nidea and Julia Clarisse M. Serrano, College of Information and Computing Sciences, University of Santo Tomas

- **Published dashboard:** https://public.tableau.com/app/profile/jyro.alexis.nidea/viz/SDG4EducationPipelineLeak
- **SDG addressed:** SDG 4 Quality Education (Targets 4.1 and 4.3)

## What this project does

Using six World Development Indicators for 100 countries (1992–2024), the project finds where students leave the education pipeline (primary → secondary → tertiary) and tests whether government education spending is associated with primary completion. The dashboard has two tabs:

- **Planners:** for national education planners and policy analysts (efficiency quadrant, top and bottom 10 gaps, spending vs completion, income and region filters, definitions).
- **Public:** for the general public and journalists (headline, gap map, slope chart, trend over time, phone layout).

## Repository contents

| Path | Description |
|---|---|
| `data/raw/` | The six WDI indicator CSV files as downloaded from World Bank Open Data |
| `data/CLASS_2026_10_08.xlsx` | World Bank country classification (region and income group), FY2027 |
| `data/DataVizD 10 Dataset.csv` | Prepared panel from Tableau Prep: one row per country-year with all six indicators |
| `prep/` | Tableau Prep flow (`.tfl`) that cleans, pivots, and joins the raw files |
| `tableau/workbook.twbx` | Packaged Tableau workbook with all charts and both dashboards (data included) |
| `figures/` | Chart and dashboard images used in the report |

## Indicators

| Code | Indicator |
|---|---|
| SE.PRM.ENRR | School enrollment, primary (% gross) |
| SE.SEC.ENRR | School enrollment, secondary (% gross) |
| SE.TER.ENRR | School enrollment, tertiary (% gross) |
| SE.PRM.CMPT.ZS | Primary completion rate (% of relevant age group) |
| SE.ADT.LITR.ZS | Literacy rate, adult total (% of people ages 15 and above) |
| SE.XPD.TOTL.GD.ZS | Government expenditure on education, total (% of GDP) |

## Setup

### Requirements
- Tableau Desktop or Tableau Public (2024.x or later) to open the workbook
- Tableau Prep Builder to open and re-run the prep flow (optional; the prepared CSV is included)
- SAS Viya for the exploratory statistics (optional)

### Open the dashboard workbook
Open `tableau/workbook.twbx` in Tableau Desktop or Tableau Public. The data is packaged inside, so no reconnection is needed.

### Re-run the data preparation (optional)
1. Open `prep/` in Tableau Prep Builder.
2. If asked, point each input step to the matching file in `data/raw/`.
3. Run the flow. It writes `DataVizD 10 Dataset.csv`.

## Data preparation steps
1. Reset the header so data start at row 6 (WDI files begin with metadata rows).
2. Keep years 1992–2024.
3. Pivot each indicator file from wide (one column per year) to long (one row per country-year).
4. Inner-join the six files on country code and year (only country-years with all six indicators remain).
5. In Tableau, relate the World Bank classification (`List of economies` sheet) on Country Code = Code, and remove the 11 group aggregates (for example EAP, ECA, IDA total) with a data source filter on Income group (non-null values), leaving 100 countries.
6. In Tableau, derive Gap₁ (primary − secondary), Gap₂ (secondary − tertiary), and flags for gross ratios above 100% as calculated fields.
7. Save the data source as an extract for publishing to Tableau Public.

## Data sources
- World Bank. *World Development Indicators.* https://databank.worldbank.org/source/world-development-indicators
- World Bank. *Country and Lending Groups* (FY2027). https://datahelpdesk.worldbank.org/knowledgebase/articles/906519

## AI use
Claude (Anthropic) was used to guide the Tableau chart and dashboard construction, check literature sources, and draft and edit the report. The team ran all analyses and checked every reported value.
