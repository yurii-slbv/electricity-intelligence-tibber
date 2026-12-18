# Electricity Intelligence — Tibber

Can data help households spend less on electricity without consuming less?

This independent mini-project, prepared for Heroes Academy, explores how Tibber uses data and tests the potential savings from changing when household appliances consume electricity in the Netherlands.

## Project deliverables

- [Presentation (PDF)](presentation_electricity_intelligence_tibber.pdf)
- [Interactive Tableau dashboard](https://public.tableau.com/views/dashboard_electricity_prices_intelligence/el_price_intelligence)
- [Tableau packaged workbook](dashboard_electricity_prices_intelligence.twbx)

## Methodology

The analysis uses Dutch day-ahead wholesale electricity prices from December 2024 to November 2026. A simulated household of three people includes 14 devices across nine appliance types.

Three scenarios are compared using the same appliances, usage frequency and total energy consumption:

- **Baseline:** fixed schedule based on everyday habits.
- **Smart:** fixed optimised schedule based on the previous year's prices.
- **Data-driven:** daily schedule optimised using day-ahead prices.

The schedules respect assumed household routines and device availability.

## Results

| Scenario | Annual cost | Savings vs. baseline |
| --- | ---: | ---: |
| Baseline | €508.79 | — |
| Smart | €316.81 | 37.7% |
| Data-driven | €305.67 | 39.9% |

- Total modelled electricity consumption remained unchanged at approximately 2,845 kWh.
- Daily optimisation saved €203.12 per year in the simulation.
- A fixed schedule based on historical prices captured 94.5% of the savings achieved by daily optimisation.
- Electric vehicle charging accounted for approximately 73% of total data-driven savings.

## Notebooks

| Notebook | Description |
| --- | --- |
| [01_data_extraction.ipynb](01_data_extraction.ipynb) | Retrieve historical electricity prices via the Energy-Charts API. |
| [02_data_cleaning_eda.ipynb](02_data_cleaning_eda.ipynb) | Clean, standardise and explore electricity price data. |
| [03_household_appliances.ipynb](03_household_appliances.ipynb) | Define appliance characteristics and household usage patterns. |
| [04_scenario_modeling.ipynb](04_scenario_modeling.ipynb) | Simulate schedules, calculate costs and compare savings. |

To reproduce the analysis, keep the CSV files and notebooks in the same directory and run the notebooks in numerical order using Python and Jupyter. The included CSV files also provide the data and exported results.

## Data sources and tools

- [Fraunhofer ISE Energy-Charts API](https://api.energy-charts.info/) — historical wholesale electricity prices.
- [EPREL](https://eprel.ec.europa.eu/screen/home) and manufacturer specifications — appliance characteristics.
- [Tibber](https://tibber.com/nl) — product research and inspiration for the scenarios.
- Python, pandas, Requests, Jupyter Notebook, Matplotlib and Tableau.

## Limitations

The household and its usage patterns are simulated. Each appliance is modelled with constant power during its operating cycle. The comparison covers selected appliances over one year and excludes taxes and supplier fees. The results represent potential wholesale electricity cost savings under the model assumptions, not guaranteed savings on a household bill or actual Tibber customer results.
