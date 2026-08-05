# Population Distribution Analysis

This project analyzes total population data from the World Bank World Development Indicators dataset. The notebook focuses on the latest available year in the dataset, 2024, and produces summary statistics plus visualizations for population distribution and the largest population entries.

## Project Files

| File | Description |
| --- | --- |
| `Analysis.ipynb` | Jupyter Notebook containing the full data loading, cleaning, analysis, and visualization workflow. |
| `API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv` | Main World Bank population dataset for indicator `SP.POP.TOTL` from 1960 to 2024. |
| `Metadata_Country_API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv` | Country and economy metadata, including region, income group, and special notes. |
| `Metadata_Indicator_API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv` | Indicator metadata describing total population and its source organizations. |
| `population_histogram.png` | Histogram showing the distribution of 2024 population values. |
| `top10_population.png` | Bar chart of the top 10 largest 2024 population entries. |

## Dataset Overview

- Source: World Development Indicators
- Last updated: 2025-07-01
- Indicator: `Population, total`
- Indicator code: `SP.POP.TOTL`
- Year coverage: 1960 to 2024
- Main dataset size: 266 rows and 70 columns
- Latest-year analysis: 2024
- Non-null 2024 population entries after cleaning: 265
- Missing 2024 population entries: 1
- Duplicate rows found in the selected 2024 analysis data: 0

The indicator represents total population using a de facto definition, counting all residents regardless of legal status or citizenship. Values are midyear estimates.

## Analysis Workflow

The notebook performs the following steps:

1. Imports `pandas` for data processing and `matplotlib` for visualization.
2. Loads the main World Bank CSV using `skiprows=4` to remove dataset metadata rows.
3. Inspects the dataset using `head()`, `shape`, `columns`, `info()`, `describe()`, and missing-value counts.
4. Selects the `Country Name` and `2024` columns.
5. Renames the selected columns to `Country` and `Population`.
6. Removes rows with missing population values.
7. Checks for duplicate rows.
8. Calculates summary statistics such as total entries, maximum population, minimum population, and average population.
9. Extracts the top 10 and bottom 10 population entries for 2024.
10. Creates a histogram of population distribution.
11. Creates a bar chart for the top 10 largest population entries.

## Key 2024 Findings

- Total cleaned entries analyzed: 265
- Average population: 331,886,913
- Median population: 10,876,981
- Largest entry: World, with 8,142,056,446 people
- Smallest entry: Tuvalu, with 9,646 people

Top 10 entries by 2024 population:

| Rank | Entry | Population |
| ---: | --- | ---: |
| 1 | World | 8,142,056,446 |
| 2 | IDA & IBRD total | 6,926,456,321 |
| 3 | Low & middle income | 6,563,719,861 |
| 4 | Middle income | 5,939,111,763 |
| 5 | IBRD only | 4,979,720,059 |
| 6 | Early-demographic dividend | 3,552,278,604 |
| 7 | Lower middle income | 3,120,983,658 |
| 8 | Upper middle income | 2,818,121,105 |
| 9 | East Asia & Pacific | 2,388,378,491 |
| 10 | Late-demographic dividend | 2,328,890,789 |

Note: The World Bank dataset includes countries, territories, regions, income groups, and other aggregate classifications. Because of this, the current top 10 output is not a country-only ranking.

## Visualizations

The project includes two generated charts:

- `population_histogram.png`: shows how 2024 population values are distributed across entries.
- `top10_population.png`: shows the 10 largest 2024 population entries.

## Requirements

Install the following Python packages before running the notebook:

```bash
pip install pandas matplotlib jupyter
```

## How to Run

1. Open the project folder.
2. Start Jupyter Notebook:

```bash
jupyter notebook
```

3. Open `Analysis.ipynb`.
4. Run the notebook cells from top to bottom.

The notebook reads the CSV files from the project root and generates the charts during execution.

## Possible Improvements

- Filter out aggregate entries to create a country-only ranking.
- Compare population trends across multiple years instead of only 2024.
- Add regional summaries using the country metadata file.
- Improve chart formatting by using population values in billions or millions.
- Save the top 10 chart directly from the notebook for reproducible output.
