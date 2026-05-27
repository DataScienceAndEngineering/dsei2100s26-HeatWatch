# Data Setup Instructions for Large Files

## Local Setup

Data Set for the Building Structure and Energy Use:

1.  Download the raw csv files from the URLs below.
2.  Place the downloadeded file directly into the `data/raw/` directory.
3.  **Do not** commit this file to GitHub. Ensure `.gitignore` is active.
4.  Rename the files to the corresponding name below for consistency.

## Files can be found from the NYC Open DATA Website:
For the the building structure and energy use dataset [Building Structure and Energy Use](https://data.cityofnewyork.us/Environment/NYC-Building-Energy-and-Water-Data-Disclosure-for-/5zyy-y8am/about_data)

Rename the downloaded file to `LL84.csv` and place it in the `data/raw/` directory.

** We shall be renaming the building_structure_and_energy_use.csv to LL84.csv but users should have a copy named this to run all notebooks properly.




For the Housing Complaints data set [Housing Maintenance Code Complaints and Problems](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Complaints-and-Problems/ygpa-z7cr/data_preview)

Rename the downloaded file to `housing_complaints.csv` and place it in the `data/raw/` directory.

For the Housing Violations data set [Housing Maintenance Code Violations](https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Violations/wvxf-dwi5/about_data)

Rename the downloaded file to `housing_violations.csv` and place it in the `data/raw/` directory.




**Filtering on the NYC Open Data Website:**
To reduce the size of these datasets, since they are quite large, we applied filters on the NYC Open Data Website before downloading the raw files since we only need a subset of the data for our project. The filters we applied are as follows:
- For the Building Structure and Energy Use Dataset, we made no changes and the user can download as is from the website. 
- For the Violations Dataset, applied the following filters in the NYC Open Data Website before downloading:
    - Select only the following columns: "NOVDescription","BIN","ViolationStatus"
    - Clear any rows with missing BIN values
    - Violation Status: Open
  Then Download the raw file and rename it to `filtered violations.csv` and place it in the `data/raw/` directory.
Create another folder data/processed/Big Filter and rename this NOVBINVIO.csv since several notebooks will use this relative import and must exist
- For the Complaints Dataset, applied the following filters in the NYC Open Data Website before downloading:
    - Complaint Status: Open or Problem Status: Open
    - Select only the columns:
   "BIN", "Problem Status", "Complaint Status", "Minor Category", "Major Category"
  Then Download the raw file and rename it to `filtered complaints.csv` and place it in the `data/raw/` directory.