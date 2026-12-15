# Evaluation of Formula 1 Upgrades Effectiveness
### Do Formula 1 car upgrades improve performance?

**Web & Data Science Project — Politecnico di Milano, A.Y. 2026/27 — Team 25**

This project investigates whether technical upgrades introduced by Formula 1 teams lead to measurable improvements in car performance, and whether certain development strategies are more effective than others.

The analysis combines FIA car-presentation documents, OpenF1 timing data and FastF1 event calendars to study the 2024, 2025 and 2026 seasons.

## Main findings

The estimated average effect of performance upgrade packages is small and not statistically distinguishable from zero:

| Period | Estimated effect | 95% confidence interval |
|---|---:|---:|
| 2024–2025 | +0.108 pp | [−0.09, +0.29] |
| 2026 | −0.004 pp | [−0.39, +0.57] |

Positive values indicate an improvement in relative lap-time performance.

The results suggest a small positive association in 2024–2025, while no measurable average improvement is detected in 2026. However, the confidence intervals include zero in both cases, so the analysis does not provide sufficient statistical evidence of a systematic upgrade effect.

Additional findings include:

- Upgrade effects appear short-lived, with improvements tending to fade over subsequent races.
- Larger upgrade packages do not systematically produce greater performance gains.
- Upgrade characteristics do not provide reliable out-of-sample predictions of their performance effects.
- Results for 2026 are particularly uncertain because of the limited number of independent Grand Prix observations.

## Research question and objectives

The main research question is:

**Do the upgrades teams bring to a Grand Prix improve their performance, and which development strategies appear most effective?**

The project addresses this question through two separate evaluations:

- **2024–2025:** seasons analysed together, but with performance comparisons always made within the same season and car generation.
- **2026:** analysed separately because of the introduction of new technical regulations.

The unit of analysis is the team × race weekend.

The project also investigates upgrade package size, component categories, comparisons between teams, geographical patterns across the calendar and the possibility of predicting upgrade effectiveness.

## Data sources

Three main sources are used:

| Source | Data collected | Role in the project |
|---|---|---|
| FIA | Car Presentation Submissions PDFs | Technical upgrade declarations, components and stated reasons |
| OpenF1 | Lap times, sector times, driver and team information, pit stops and race-control messages | Construction of performance indicators |
| FastF1 | Event calendars, round numbers, Grand Prix names and dates | Calendar reference and event matching |

**Manual data corrections**

Some FIA documents contain tables that cannot be reliably extracted automatically, for example when information is embedded in images or presented in inconsistent layouts.

These cases were checked manually against the original documents. The corrections are stored in:

`data/raw/fia_manual_updates.csv`

The manual file is versioned together with the analysis to ensure that the same corrections can be applied when reproducing the results.

**Data availability**

The repository includes derived datasets used by the analysis, including precomputed driver and team supertimes.

Original raw FIA and OpenF1 data are not redistributed as a complete archive. They are retrieved from their respective sources when needed.

OpenF1: https://openf1.org/

FIA: https://www.fia.com/

FastF1: https://docs.fastf1.dev/

## Methodology

### Performance measurement

Performance is evaluated using an ideal lap constructed by combining the best valid sector times achieved by each team during a race weekend.

The resulting lap time is expressed as a percentage gap relative to the median team in the same Grand Prix (`rel_gap`).

A lower gap indicates better relative performance.

### Upgrade package definition

An upgrade package consists of the performance-related components introduced by a team at a given Grand Prix.

The reference specification considers packages containing at least four performance-related components, excluding the initial car-launch declarations.

### Effect estimation

The main analysis uses a difference-in-differences-style approach.

For each eligible upgrade package, the change in relative performance between a pre-upgrade baseline and a post-upgrade evaluation window is compared with the corresponding change among teams without performance upgrades in the same window.

The reference specification uses:

- Baseline: two races before the upgrade.
- Evaluation window: up to two races, including the upgrade Grand Prix.
- Control teams: teams without performance upgrades during the evaluation window.
- Package threshold: at least four performance-related components.

Confidence intervals are calculated using a bootstrap that resamples entire Grand Prix weekends, accounting for the fact that packages introduced at the same event share race conditions and control teams.

Alternative baseline and evaluation-window lengths, different package definitions and additional robustness checks are also investigated.

### Predictive analysis

A separate predictive model evaluates whether upgrade characteristics can explain or predict subsequent performance improvements.

Ridge regression and Random Forest models are evaluated using out-of-sample validation schemes, including leave-one-GP-out, forward-in-time and past-seasons-to-next-season validation.

## Repository structure

```text
team-25-Web_and_data_science_project/
│
├── Progetto_v8.ipynb
├── requirements.txt
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── fia_manual_updates.csv
│   │   ├── fia_pdfs/
│   │   └── openf1/
│   │
│   └── processed/
│       ├── supertimes_driver_2024.csv
│       ├── supertimes_team_2024.csv
│       ├── supertimes_driver_2025.csv
│       ├── supertimes_team_2025.csv
│       ├── supertimes_driver_2026.csv
│       ├── supertimes_team_2026.csv
│       └── ...
│
├── reports/
│   ├── WDS_REPORT.pdf
│   └── AI_Use_and_error_analysis.pdf
│
└── presentation/
    └── presentation.pdf
```

The structure above describes the intended organization of the project. Some raw-data and cache files are generated locally during execution and are not necessarily included in the repository.

## Installation and requirements

The project was developed and tested using **Python 3.13.5**.

Git, Python and pip are required. An internet connection is necessary to retrieve data that are not already available locally.

### 1. Clone the repository

Open a terminal and run:

```bash
git clone https://github.com/gabrielestellini/team-25-Web_and_data_science_project_26-27-f1-upgrade-effects.git
```

Move into the project directory:

```bash
cd team-25-Web_and_data_science_project_26-27-f1-upgrade-effects
```

### 2. Create a virtual environment

Creating a separate environment is recommended to avoid conflicts with other Python installations.

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

Upgrade pip and install the required packages:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch JupyterLab

If JupyterLab is not already included in the installed dependencies, install it:

```bash
pip install jupyterlab
```

Start JupyterLab:

```bash
jupyter lab
```

A browser window will open with the JupyterLab interface.

Navigate to the project directory and open:

`Progetto_v8.ipynb`

Make sure that the selected notebook kernel corresponds to the virtual environment created in step 2.

## Running the notebook

The complete analysis is contained in `Progetto_v8.ipynb`.

To reproduce the results:

1. Open the notebook in JupyterLab.
2. Select the Python kernel associated with the project environment.
3. Select **Kernel → Restart Kernel and Run All Cells**.
4. Wait for all data-processing and analysis cells to finish.

The notebook is written in Italian, while the technical report and this README are in English.

### Data collection and caching

The notebook uses a combination of downloaded and precomputed datasets to reduce execution time and unnecessary API requests.

**FIA data**

FIA car-presentation PDFs are downloaded and parsed automatically when they are not already available locally. Manual corrections are applied using `data/raw/fia_manual_updates.csv`.

**OpenF1 data**

The notebook retrieves historical timing information through the OpenF1 API.

Raw API responses are cached locally in `data/raw/openf1/`, allowing previously downloaded information to be reused in subsequent executions.

**Precomputed supertimes**

The repository includes derived driver and team supertimes for the 2024, 2025 and 2026 seasons.

When the corresponding CSV files are available, the notebook loads them directly rather than recalculating all timing indicators from the original API data.

If some race weekends are missing, the notebook attempts to retrieve only those missing rounds.

The `FORCE` parameter in the notebook controls whether existing supertime datasets should be regenerated:

```python
FORCE = False
```

Keeping `FORCE = False` is recommended for normal execution. Setting it to `True` forces the collection and recalculation of timing data and can significantly increase execution time.

**Important:** A complete first execution may take longer because
