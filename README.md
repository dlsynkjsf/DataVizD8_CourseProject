# Growth vs. Green: Exploring Forest Change Through Land Use and Development

Course project for Data Visualization (4CSD), College of Information and Computing Sciences, University of Santo Tomas. Group DataVizD8:

- Marc Ellis A. Axalan
- Johanna Louisse V. Carigma
- Nikolas Josef P. Dalisay

The project uses World Bank data to look at how forest area changed from 1990 to 2023 in 217 economies, and how that change relates to agricultural land, rural population, and GDP per capita. It ties to SDG 15: Life on Land.

Live dashboard on Tableau Public: <https://public.tableau.com/app/profile/nikolas.josef.dalisay/viz/DataVizD8_Combined_Dashboard/Citizen>

The full paper is in [docs/DataVizD8 - 4CSD - Project.pdf](docs/DataVizD8%20-%204CSD%20-%20Project.pdf).

## Research questions

1. How has forest area changed across countries, regions, and income groups from 1990 to 2023?
2. How are agricultural land use and rural population related to forest area and possible land-use pressure?
3. How does GDP per capita relate to forest area, and which countries show unusual environment and development patterns?

## Repository contents

```
data/
  raw/
    indicators/        World Bank indicator CSVs, one per indicator, years 1960-2025
    metadata/          Country metadata (region, income group) and indicator definitions
  processed/
    DataVizD8_CleanedDataset.csv   Cleaned dataset used by every workbook
tableau/
  prep/
    DataVizD8_InitialCleaning.tflx   Full Tableau Prep flow, packaged with its input data
    DataVizD8_InitialCleaning.tfl    Early draft of the flow (see note below)
  workbooks/
    Axalan_Visualizations.twbx       Country comparison bar chart, forest vs. development scatter plot
    Carigma_Visualizations.twbx      GDP and forest change bar chart, forest change by group chart
    Dalisay_Visualizations.twbx      Land use stacked area chart, forest change map
  dashboard/
    DataVizD8_Combined_Dashboard.twbx   Final Citizen and Director dashboards
docs/
  DataVizD8 - 4CSD - Project.pdf      Project paper
```

The project has no code scripts. All data processing happens in the Tableau Prep flow, and all visualizations are Tableau workbooks.

## Data

All data comes from the World Bank's [World Development Indicators](https://data.worldbank.org/indicator), downloaded as CSV. The four indicators are:

| Indicator | World Bank code | Raw file |
|---|---|---|
| Forest area (% of land area) | AG.LND.FRST.ZS | `data/raw/indicators/forest_area_prct.csv` |
| Agricultural land (% of land area) | AG.LND.AGRI.ZS | `data/raw/indicators/agricultural_land_prct.csv` |
| Rural population (% of total population) | SP.RUR.TOTL.ZS | `data/raw/indicators/rural_population_prct.csv` |
| GDP per capita (current US$) | NY.GDP.PCAP.CD | `data/raw/indicators/gdp_per_capita_usd.csv` |

Region and income group come from `data/raw/metadata/country_metadata.csv`. The other four metadata files hold the World Bank's definition and source for each indicator. The flow doesn't read them; they're kept for reference.

### Cleaned dataset

`data/processed/DataVizD8_CleanedDataset.csv` has 7,378 rows, one per economy per year, covering 217 economies from 1990 to 2023. Its columns are:

| Column | Description |
|---|---|
| Country Code | ISO3 code, e.g. `PHL` |
| Year | 1990 to 2023 |
| Country Name | Economy name |
| Region | World Bank region |
| Income Group | World Bank income group |
| Forest Area (%) | Share of land area under forest |
| Rural Population (%) | Share of population living in rural areas |
| GDP per Capita (Current USD) | GDP per capita in current US dollars |
| Agricultural Land (%) | Share of land area used for agriculture |

Missing indicator values are left blank (null) and were not filled in with zeros or estimates, since a missing value doesn't mean the true value is zero. Rural population has no gaps. Forest area is missing in 317 rows, GDP per capita in 363, and agricultural land in 390.

## Requirements

- Tableau Desktop 2026.2 or later to open and edit the workbooks. The workbooks were saved with versions 2026.2.1 to 2026.2.4, and older versions may refuse to open them. Tableau Public (the free desktop app) can also open the `.twbx` files.
- Tableau Prep Builder to open and run the cleaning flow.

Students can get both Tableau Desktop and Prep Builder for free through the Tableau for Students program.

## Setup

### Get the files

Clone the repository:

```
git clone https://github.com/dlsynkjsf/DataVizD8_CourseProject
cd DataVizD8_CourseProject
```

Or download the ZIP from GitHub and extract it.

### View the dashboard

The quickest way is the Tableau Public link above, which needs only a browser.

To open it locally, open `tableau/dashboard/DataVizD8_Combined_Dashboard.twbx` in Tableau Desktop or Tableau Public. The `.twbx` file is a packaged workbook with its data inside, so it opens without any path setup. Switch between the two dashboards with the tabs at the bottom.

The individual workbooks in `tableau/workbooks/` open the same way.

### Rebuild the cleaned dataset

1. Open `tableau/prep/DataVizD8_InitialCleaning.tflx` in Tableau Prep Builder. The raw CSVs are packaged inside the flow, so the input steps load without changes. If you edit the files in `data/raw/` and want the flow to use them, select each input step and point it to the matching file.
2. Select the Output step at the end of the flow. Its location still points to a folder on the machine where the flow was built, so change it to the repository's `data/processed/` folder. Set the file name to `DataVizD8_CleanedDataset.csv` so the workbooks find it (the flow's default name is `DataVizD8_Cleaned.csv`).
3. Click Run Flow.

The result should have 7,378 rows and the 9 columns listed above.

Use the `.tflx` file, not the `.tfl`. The `.tfl` is an early draft that only loads and pivots the four indicator files; it has no joins, no country metadata, and no output step. It also reads its inputs from absolute paths under `D:\4CSD\DataViz\DataVizD8_CourseProject\`, so it only opens cleanly from that exact location.

### Point a workbook at a new dataset

If you rebuild the CSV and want a workbook to use it:

1. Open the workbook in Tableau Desktop.
2. Go to the Data Source tab and use Edit Connection to select your new `DataVizD8_CleanedDataset.csv`.
3. The combined dashboard uses an extract, so also refresh it with Data > DataVizD8 Cleaned Dataset > Extract > Refresh.

## How the data was prepared

The Tableau Prep flow does the following:

1. Loads the four indicator CSVs and the country metadata CSV.
2. Drops the year columns outside 1990 to 2023 from each indicator file.
3. Pivots the year columns into rows, so each row is one economy in one year, and renames the value column after its indicator. Then removes the Indicator Name and Indicator Code columns.
4. Joins the four indicators with full outer joins on Country Code and Year, removing the duplicate key fields each join creates.
5. Joins the country metadata on Country Code to add Region and Income Group.
6. Removes rows with no region. This drops the World Bank's aggregate rows, such as "World" and "Africa Eastern and Southern", leaving only individual economies.
7. Writes the result to CSV.

Values are kept in their original units, with no scaling or normalization. After the flow ran, we checked that no Country Code and Year pair appears twice.

## Visualizations and dashboards

The final workbook has two dashboards, built from six charts. Each group member made two of the charts in their own workbook, and they were then combined.

### Citizen dashboard

Written for the general public: simple chart types, plain titles, and a few filters.

| Chart | Sheet in combined workbook | Built by |
|---|---|---|
| Stacked area chart of forest, agricultural, and remaining land over time | Land Use Over Time | Dalisay |
| Horizontal bar chart comparing forest cover across countries | Country Comparison | Axalan |
| Bar chart counting economies by GDP and forest change outcome (e.g. "GDP up, forests down") | GDP & Forest Change | Carigma |

### Director dashboard

Written for sustainable development directors who need comparisons and outliers quickly.

| Chart | Sheet in combined workbook | Built by |
|---|---|---|
| Scatter plot of forest area against GDP per capita (log scale), agricultural land, or rural population | Forest & Development | Axalan |
| Diverging bar chart of average forest change by region or income group | Forest Change by Group | Carigma |
| Choropleth map of forest change by country | Forest Change Map | Dalisay |

Both dashboards have start and end year controls. The sheets named "Citizen year validation" and "Director year validation" show a warning when the start year isn't earlier than the end year.

## Data source and credit

World Bank, World Development Indicators, <https://data.worldbank.org/indicator>, licensed under CC BY 4.0. Forest and agricultural land data originate from FAO; rural population data from the UN World Urbanization Prospects.
