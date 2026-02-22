# dwd-esgf-forecast-qa-metadata
Python Script to download DWD ESGF seasonal and decadal forecast QA dataset
# DWD Seasonal and Decadal Forecast Quality Assurance (QA)
This repository provides documentation and a Jupyter Notebook to help users download the **DWD ESGF Seasonal and Decadal Forecast QA dataset** from the **ESGF MetaGrid** portal.  

## Source Information
- **Source:** ESGF MetaGrid (Earth System Grid Federation)  
- **Institute:** DWD (Deutscher Wetterdienst)

## MetaGrid Selection Filters
The following filters were applied in the ESGF MetaGrid portal to identify the dataset:

- **Project:** ClimatePredictionsDE  
- **Institute:** DWD  
- **Experiment:**  
  - `seasonal_qa`  
  - `decadal_qa`

## Content Summary
- **Data type:** Forecast Quality Assurance, anomalies, and error metrics  
- **Repository content:**  
  - Jupyter Notebook to automate downloading the dataset  
  - Documentation of dataset structure and filters  

### Description
The dataset consists of NetCDF files providing information on forecast anomalies and error characterization for DWD climate models:

1. **Seasonal QA (`seasonal_qa`)**  
   Quality metrics and anomaly data for short‑term climate oscillations and seasonal outlooks.

2. **Decadal QA (`decadal_qa`)**  
   Quality assurance for long‑term climate predictability and decadal‑scale forecasting errors.

## How to Download the Data
To download them:

### Step 1 — Download the ESGF wget script
1. Visit the ESGF MetaGrid portal.  
2. Apply the filters listed above.  
3. Download the generated **`wget.sh`** file.

### Step 2 — Use the Jupyter Notebook in This Repository
1. Place the downloaded `wget.sh` file in the same directory as the notebook.  
2. Open the `.ipynb` notebook.  
3. **Define the file path** of the `wget.sh` inside the notebook.  
4. **Run the notebook** to automatically download all files referenced in the wget script.


