HeatWatch
==============================

Predicting Buildings That Might Be Indoor Heat-Traps in Summer

Project Organization
------------

    dsei2100s26-HeatWatch/
    |-- README.md
    |-- docs/
    |   |-- proposal.md          # <-- Your proposal goes here
    |   +-- meetings/
    |       +-- raw/             # Meeting transcripts (.vtt, .txt) -- no audio/video
    |-- data/
    |   |-- raw/                 # Original, immutable data (NOT in repo -- see .gitignore)
    |   |-- processed/           # Cleaned data ready for modeling (NOT in repo)
    |   +-- README.md            # Download instructions: where to get the data
    |-- notebooks/
    |   |-- experiments/         # EDA, prototyping, tuning -- exploratory work
    |   +-- reports/             # Polished, reproducible -- generates final figures/tables
    |-- src/
    |   +-- __init__.py
    |-- models/                  # Saved model artifacts (NOT in repo -- see .gitignore)
    |-- reports/
    |   +-- figures/
    |-- requirements.txt         # Python dependencies
    |-- .gitignore               # Excludes audio/video, data, models, archives
    +-- Makefile                 # Optional: for reproducibility

**Notebook naming convention:** Use the format `<stage>.<number>-<author>-<description>.ipynb`, where stage indicates the project phase (0 = EDA, 1 = baseline, 2 = model comparison, 3 = evaluation). This convention applies within each subfolder. Examples: `notebooks/experiments/0.1-alice-eda.ipynb`, `notebooks/experiments/1.1-bob-baseline-logreg.ipynb`, `notebooks/reports/3.1-team-final-figures.ipynb`.

--------

<p><small>Project based on the <a target="_blank" href="https://drivendata.github.io/cookiecutter-data-science/">cookiecutter data science project template</a>. #cookiecutterdatascience</small></p>