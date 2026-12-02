# Steam Game Price and Player Review Analysis

A CSC 366 data analysis project exploring how game prices relate to player ratings across Steam genres. The project combines Steam Store information, review summaries, player counts, and SteamSpy data, then uses Python to clean the dataset and compare pricing with the percentage of positive reviews.

**Research question:** How does the relationship between game price and player ratings vary across Steam genres?

[Explore the notebook](Steam_EDA.ipynb) · [View the dataset](output.csv) · [View the scraper](api_scraper.py)

## Project overview

Higher prices might lead players to expect a better game, but price alone does not explain how well a game is received. This project examines that relationship while accounting for discounted prices, free-to-play games, inconsistent genre labels, and differences in review counts.

The work covers API data collection, nested JSON processing, data cleaning, exploratory analysis, and correlation testing. Player reception is measured using the share of collected reviews that are positive, rather than the number of players or the total number of reviews.

## Analysis versions

The repository notebook and the completed project report represent different stages of the analysis. Their results should be read with their methods in mind.

| Analysis | Method | Overall result |
| --- | --- | --- |
| Checked-in `Steam_EDA.ipynb` | SteamSpy current prices; free and paid records combined; 969 records with a defined positive review percentage | Pearson **r = 0.086**; Spearman **rho = 0.254** |
| Completed `Steam_EDA.pdf` report | Original listed prices; paid games analyzed separately; at least 10 reviews; genre comparisons | Pearson **r = -0.195** across **753 paid games** |

The report results are summarized below. The PDF and its updated source notebook are not currently committed to this repository, so running the checked-in notebook reproduces the preliminary analysis rather than the full report. The difference in price measures and included records changes the question being tested.

## Findings from the completed report

Within the paid-game sample, higher original prices were weakly associated with a lower percentage of positive reviews (**r = -0.195**, **p = 6.46e-08**). This is an association within the sample; it does not establish that higher prices cause lower ratings.

### Differences across genres

| Genre | Paid games | Pearson r | p-value | Significant at 0.05? |
| --- | ---: | ---: | ---: | :---: |
| Simulation | 150 | -0.304 | 0.0002 | Yes |
| Strategy | 152 | -0.197 | 0.0151 | Yes |
| Action | 520 | -0.179 | < 0.0001 | Yes |
| Massively Multiplayer | 35 | -0.144 | 0.4101 | No |
| Casual | 76 | -0.125 | 0.2824 | No |
| Adventure | 312 | -0.098 | 0.0838 | No |
| RPG | 197 | -0.098 | 0.1694 | No |
| Indie | 281 | 0.010 | 0.8625 | No |

Simulation had the strongest negative relationship. Indie showed almost no linear relationship between price and positive review share. A nonsignificant result does not establish that price has no relationship with ratings.

Games can belong to multiple genres, so genre counts overlap. The significance labels use the report's unadjusted p-values, without a correction for multiple comparisons.

### Additional comparisons

- **Price groups:** Games priced at $40 or more had a median positive review share of about **85.6%**, compared with **92.3%** for games priced from $10 to under $20.
- **Review-count sensitivity:** The paid-game correlation stayed negative when the minimum review count increased. It changed from **-0.195** at 10 reviews to **-0.318** at 10,000 reviews, with 651 games remaining at the higher threshold.
- **Free versus paid:** After applying the minimum-review filter and excluding the report's `Delisted` group, the mean positive review share was **76.5%** for 125 free-to-play games and **87.5%** for 753 paid games. These are averages of game-level ratios, not a pooled percentage of all reviews.

## Data collection and preparation

The included `output.csv` contains **1,000 Steam app records and 570 columns**. Many columns come from nested API responses, including store descriptions, tags, prices, and review information. The notebook selects 11 fields for its initial analysis.

### Collection sources

| Source | Information collected |
| --- | --- |
| SteamSpy `request=all&page=0` | Initial list of AppIDs; the scraper takes the first 1,000 returned |
| Steam Store `appdetails` | App metadata, genres, free-to-play flag, regional price and currency |
| Steam Store `appreviews` with `language=all` | Positive, negative, and total review counts from `query_summary` |
| Steam Web API `GetNumberOfCurrentPlayers` | Current player count at collection time |
| SteamSpy `request=appdetails` | Additional metadata, tags, current price, and original listed price |

The scraper merges responses by AppID and writes them to `data/raw_steam_snapshot.json`. It saves a checkpoint every 50 processed records, pauses between games, and applies a cooldown if the Store endpoint returns HTTP 429.

The script does not sort the sample by current player count. The dataset should therefore be described as a SteamSpy-derived sample rather than a verified ranking of the 1,000 most-played games. A fresh collection may return different apps and values.

### Main cleaning decisions

The checked-in notebook renames fields, parses serialized genre lists with `ast.literal_eval`, checks duplicate AppIDs and missing values, converts price units, investigates zero-price records, and calculates positive review percentages.

The completed report extends that preparation by:

1. Using `steamspy_data.initialprice / 100` as the original listed price in USD. This is the undiscounted price recorded at collection time, not necessarily the historical launch price. `steamspy_data.price` represents the current price and may reflect a sale.
2. Keeping regional Store prices separate rather than treating different currencies as directly comparable.
3. Mapping genre IDs to consistent English labels and allowing each game to appear in every applicable genre.
4. Separating paid games, free-to-play games, and zero-price non-free records labeled `Delisted` by the report.
5. Removing records with missing review totals or fewer than 10 reviews, leaving **963 records**, including **753 paid games**. Genre tests use groups with at least 25 paid games.

The main response variable is:

`positive review ratio = positive reviews / total reviews`

The report examines distributions, price-group comparisons, genre trends, and Pearson correlations at a significance level of 0.05. Its charts include histograms, scatterplots, boxplots, a genre/price heatmap, and a correlation bar chart. Those charts are not included in the preliminary repository notebook.

## Repository contents

| File | Purpose |
| --- | --- |
| [`api_scraper.py`](api_scraper.py) | Collects and combines Steam and SteamSpy API responses |
| [`output.csv`](output.csv) | Included flattened dataset used by the notebook |
| [`Steam_EDA.ipynb`](Steam_EDA.ipynb) | Preliminary cleaning, descriptive statistics, and overall correlations, with saved outputs |
| [`requirements.txt`](requirements.txt) | Pinned collection and data-processing dependencies |
| [`.gitignore`](.gitignore) | Excludes local environments, `.env` credentials, and common Python artifacts |

## Run the included analysis

You can read the notebook and its saved outputs directly on GitHub. To run it locally, install Git and Python 3, then clone the repository:

```bash
git clone https://github.com/jxvoy23/csc366-steam-analysis.git
cd csc366-steam-analysis
python -m venv .venv
```

Activate the environment on macOS/Linux:

```bash
source .venv/bin/activate
```

Or in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the project dependencies and notebook tools:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab scipy
python -m jupyterlab
```

If your system uses `python3`, substitute it for `python` when creating the environment. JupyterLab and SciPy are installed separately because they are not listed in `requirements.txt`; SciPy is needed for the notebook's Spearman correlation.

Open `Steam_EDA.ipynb` and run its cells from top to bottom. Keep `output.csv` in the notebook's working directory because it is loaded with a relative path. An API key is not required to analyze the included CSV.

The completed report additionally uses Matplotlib, Seaborn, and SciPy; its LOWESS trend plot also requires Statsmodels. Installing those packages alone does not add the report's missing analysis cells to the checked-in notebook.

## Optional: collect a new snapshot

To run the scraper, obtain a Steam Web API key and create a local `.env` file in the repository root:

```dotenv
STEAM_API_KEY=your_steam_web_api_key
```

The repository ignores `.env`. Keep the real key out of source files and commits.

Run:

```bash
python api_scraper.py
```

The scraper writes JSON rather than updating `output.csv`. To prepare a fresh CSV with the same dot-separated column structure, run this Python code from the repository root after collection completes:

```python
import json
import pandas as pd

with open("data/raw_steam_snapshot.json", encoding="utf-8") as snapshot:
    records = json.load(snapshot)

pd.json_normalize(records).to_csv("output.csv", index=False)
```

This conversion replaces the included CSV. Preserve a copy if you want to retain the original sample and reported results. Collection can take substantial time because it makes four API requests per app and includes pauses and possible cooldowns. Checkpoints save progress, but the script does not resume an interrupted run automatically; rerunning it starts a new collection and overwrites the snapshot.

## Limitations and next steps

- The sample is not representative of every Steam game, and a single snapshot cannot track changes in prices or reviews over time.
- Positive review share measures reception among the collected reviews, rather than an objective measure of quality. Review counts, audience differences, and other game characteristics can affect comparisons.
- Correlation does not establish causation. Genre groups overlap, some groups are small, and the report's genre tests do not correct for multiple comparisons.
- The report's `Delisted` label is a rule-based grouping of zero-price non-free records. It does not independently confirm that every app in that group was delisted.

The next documentation and reproducibility step is to commit the completed report and its matching notebook. Further analysis could compare price changes over time, examine additional game characteristics, and test whether the patterns hold in a broader sample.
