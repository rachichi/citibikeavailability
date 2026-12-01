# Citi Bike Availability: Markov Chain Model and Simulation

ORIE 5530 final project by **Rachel Liu** and **Jahnavi Naik**.

## What we model

We model bike availability at three busy NYC Citi Bike stations with different sizes and neighborhoods:

| Station | Neighborhood | Docks |
|---|---|---|
| Broadway & E 14 St | East Village / Union Square, Manhattan | 105 |
| 9 Ave & W 33 St | Midtown West (near Penn Station), Manhattan | 92 |
| N 7 St & Driggs Ave | Williamsburg, Brooklyn | 49 |

Using August 2026 weekday trip data, each station's bike count is modeled as a Markov chain in 10-minute steps, with separate chains for the morning (00:00–12:00) and the evening (12:00–24:00). The chains are then simulated 1,000 times per station and block.

**Metric:** the average number of minutes per 12-hour block that a station is **unusable**, meaning it is empty (no bike to rent) or full (no dock to return a bike).

**Question we explore:** how often each station becomes unusable, and when a single rebalancing truck visit per block should happen (and how many bikes it should leave) to reduce that unusable time the most.

`citibike_final.ipynb` contains all of the analysis. Its figure and table numbers match the report.

## 1. Get the data

Download the August 2026 trip data (`202608-citibike-tripdata.zip`) from [Citi Bike System Data](https://citibikenyc.com/system-data). Unzip it so the six CSV files sit in a folder named `202608-citibike-tripdata/` next to the notebook:

```
citibike_final.ipynb
202608-citibike-tripdata/
    202608-citibike-tripdata_1.csv
    ...
    202608-citibike-tripdata_6.csv
```

## 2. Set up Python

Python 3.12, from this folder:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 3. Run

Open `citibike_final.ipynb` (in Jupyter or VS Code, using the `.venv` kernel) and run all cells from top to bottom. The full run takes a few minutes.

The first cell cleans the raw data and writes it to `clean-202608-citibike-tripdata/` (about 1 GB). Every later cell reads the cleaned data from there. Simulation results are reproducible: they use the fixed random seed 2026.
