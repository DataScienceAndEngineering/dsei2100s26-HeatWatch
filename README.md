# Heat Watch: Predicting Buildings That Might Be Indoor Heat-Traps in Summer

**Team Name:** Heat Mapsters

**Project Summary:** Heat Watch is a machine learning classification project that identifies "Thermal Leaks" in New York City's aging building stock by analyzing complex, non-linear structural and energy data. This predictive tool enables city agencies (like MOCEJ and DOHMH) and urban planners to transition from reactionary 311 responses to proactively prioritizing building retrofits and emergency interventions for vulnerable communities during extreme heat.

## Project Organization

---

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

---

**Workflow Execution Guide:**

To ensure a seamless transition from raw data to modeled results, please execute the Jupyter notebooks in the specific order listed below.


*Prerequisites*

Download Raw Data: Ensure all raw data files are downloaded to the designated directory.
Rename Files: You must rename your raw data files to match the naming conventions required by the scripts before starting the execution process. Failure to rename files will result in file-not-found errors.


*Execution Order*

Please run the notebooks sequentially as follows to generate the necessary cleaned datasets required for subsequent modeling tasks:

0.7-noushin-ll84-datacleaning.ipynb 

1.1-Aida-LR-LR-All.ipynb 

1.1-Aida-LR-LR-multifamily.ipynb

2.1-Aida-LR-RF-All.ipynb

2.1-noushin-IF-RF-all-buildings.ipynb

2.2-Aida-LR-RF-multifamily.ipynb

2.2-noushin-IF-RF-multifamily.pynb

2.3-noushin-IF-XGB-multifamily.ipynb 

3.1-Aida-LR-XGB-All.ipynb

3.2-Aida-LR-XGB-multifamily.ipynb

Note: The initial script (0.7-noushin-ll84-datacleaning.ipynb) is critical as it generates the master cleaned dataset used by all subsequent modeling scripts. Please ensure this step completes successfully before proceeding to the modeling phase. 

Important: This specific workflow execution guide applies only to the notebooks listed above. If you are working with Angel's notebooks, please refer to the separate workflow execution guide provided for those files. 

---

**Reproducibility:** Clone this repository, and follow the intructions in `data/README.md` to download the large datasets. Install dependencies from `requirements.txt`. Run the notebooks in order (starting with EDA) to reproduce our analysis and results.

Project based on the [cookiecutter data science project template](https://drivendata.github.io/cookiecutter-data-science/). #cookiecutterdatascience