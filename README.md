
# UFC Analytics Open Data (Cage Nightly)

Weekly UFC fighter careers, Elo ratings, judges, upsets, age curves and division trends. Updated every week from the live data on [cagenightly.com](https://cagenightly.com/data-license?utm_source=github).

Last update: **2026-12-03** · 40 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/ufc-analytics-open-data/main/data/"
df = pd.read_csv(base + "careers-fighters.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/ufc-analytics-open-data", "careers-fighters")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/ufc-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/ufc-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/ufc-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786143
- Live JSON API: https://cagenightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### careers
Fighter careers: UFC record and per-minute striking, wrestling and control numbers for every active fighter.

- `data/careers-fighters.csv` (732 rows, 36 columns)

Live JSON: https://cagenightly.com/api/open?part=careers

### ratings
Ratings: the Cage Nightly Elo rating and peak of the top 60 in each division.

- `data/ratings-divisions-heavyweight.csv` (48 rows, 7 columns)
- `data/ratings-divisions-light-heavyweight.csv` (48 rows, 7 columns)
- `data/ratings-divisions-middleweight.csv` (60 rows, 7 columns)
- `data/ratings-divisions-welterweight.csv` (60 rows, 7 columns)
- `data/ratings-divisions-lightweight.csv` (60 rows, 7 columns)
- `data/ratings-divisions-featherweight.csv` (60 rows, 7 columns)
- `data/ratings-divisions-bantamweight.csv` (60 rows, 7 columns)
- `data/ratings-divisions-flyweight.csv` (45 rows, 7 columns)
- `data/ratings-divisions-womens-bantamweight.csv` (24 rows, 7 columns)
- `data/ratings-divisions-womens-flyweight.csv` (35 rows, 7 columns)
- `data/ratings-divisions-womens-strawweight.csv` (37 rows, 7 columns)

Live JSON: https://cagenightly.com/api/open?part=ratings

### divisions
Divisions: fights, finishes by method, average length and Fight of the Night bonuses per division and year since 2005.

- `data/divisions-seasons.csv` (202 rows, 8 columns)

Live JSON: https://cagenightly.com/api/open?part=divisions

### judges
Judges and referees: scoring tendencies, dissent rate and the stoppage profile of each referee.

- `data/judges-judges.csv` (65 rows, 34 columns)
- `data/judges-referees.csv` (25 rows, 13 columns)

Live JSON: https://cagenightly.com/api/open?part=judges

### aging
Aging: win rate by age, the age gap effect, the oldest winners and peak ages by division.

- `data/aging-curve.csv` (23 rows, 6 columns)
- `data/aging-ageGap.csv` (6 rows, 3 columns)
- `data/aging-oldestWinners.csv` (12 rows, 9 columns)
- `data/aging-peaks.csv` (11 rows, 15 columns)

Live JSON: https://cagenightly.com/api/open?part=aging

### odd
Oddities: cities, altitude, home advantage, robberies, comebacks, the clock, eras and late rounds.

- `data/odd-cities.csv` (30 rows, 7 columns)
- `data/odd-altitude.csv` (4 rows, 6 columns)
- `data/odd-home-countries.csv` (4 rows, 3 columns)
- `data/odd-referees.csv` (10 rows, 9 columns)
- `data/odd-judges.csv` (7 rows, 5 columns)
- `data/odd-robberies-top.csv` (10 rows, 12 columns)
- `data/odd-comebacks-top.csv` (8 rows, 9 columns)
- `data/odd-eras.csv` (33 rows, 5 columns)
- `data/odd-lateRounds-rounds.csv` (5 rows, 3 columns)

Live JSON: https://cagenightly.com/api/open?part=odd

### predictions
Predictions: every logged pre-fight pick of the Cage Nightly Fight Model and its backtest.

- `data/predictions-logged.csv` (96 rows, 14 columns)
- `data/predictions-backtest-buckets.csv` (8 rows, 4 columns)
- `data/predictions-backtest-seasons.csv` (16 rows, 4 columns)

Live JSON: https://cagenightly.com/api/open?part=predictions

### scorecard
Scorecard: how the Fight Model picks did, with the biggest upsets.

- `data/scorecard-division.csv` (12 rows, 4 columns)
- `data/scorecard-context.csv` (6 rows, 4 columns)
- `data/scorecard-gap.csv` (4 rows, 4 columns)
- `data/scorecard-methods.csv` (8 rows, 3 columns)
- `data/scorecard-upsets.csv` (12 rows, 11 columns)

Live JSON: https://cagenightly.com/api/open?part=scorecard

### model
Model report: calibration and accuracy of the Fight Model.

- `data/model-coefs.csv` (17 rows, 5 columns)
- `data/model-buckets.csv` (8 rows, 4 columns)
- `data/model-seasons.csv` (16 rows, 6 columns)

Live JSON: https://cagenightly.com/api/open?part=model

### similar
Similar fighters: the five most alike careers for each fighter.

- `data/similar-fighters.csv` (1503 rows, 5 columns)

Live JSON: https://cagenightly.com/api/open?part=similar

## How to cite
DOI: [10.5281/zenodo.24786143](https://doi.org/10.5281/zenodo.24786143) (Zenodo, always resolves to the latest version)


> Source: Cage Nightly, cagenightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Cage Nightly with a link to https://cagenightly.com.
Full terms: https://cagenightly.com/data-license

```bibtex
@dataset{ufc_analytics_open_data,
  title     = {UFC Analytics Open Data (Cage Nightly)},
  author    = {Cage Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://cagenightly.com/data-license},
  doi       = {10.5281/zenodo.24786143}
}
```

## Notes

- Metrics are computed by Cage Nightly from public game data; definitions and methods are on https://cagenightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
