# team-25-Web_and_data_science_project_26-27-f1-upgrade-effects
Do Formula 1 car upgrades improve performance? Analysis of FIA upgrade declarations and OpenF1 session times, 2024–2026. Web &amp; Data Science project, Politecnico di Milano.

# F1 upgrade effects
Do upgrades bring measurable performance gains in Formula 1? Difference-in-differences-style analysis
of FIA car-presentation documents and OpenF1 session times, 2024–2026.

**Main finding:** <una frase, dopo il rilancio finale>

## Contents
- f1_upgrade_effects.ipynb – full analysis (run from the repo root; outputs included)
- data/raw/fia_manual_updates.csv – manual corrections to the parsed FIA PDFs
- data/processed/ – derived tables
(The notebook text is in Italian; the report is in English.)

## How to run
Python 3.13.5 (tested),
pip install -r requirements.txt, then Restart & Run All.
First run downloads the FIA PDFs and uses the OpenF1 API (internet needed, ~<tempo> min).

## Data sources
FIA car-presentation documents; OpenF1 API (https://openf1.org). Raw files are not redistributed.

## Notebook map
7 effect estimation · 8 robustness · 9–11 exploratory · 12 predictor

## License
MIT (code). Data subject to their original terms.
Course project, Web & Data Science, Politecnico di Milano – team 25.
