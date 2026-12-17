# Project-2-p53-analysis
Decide whether that gene's expression responds to loss of p53 function in human tumours — and if so, in which direction.

Notebook 1- load and clean data: 
In this notebook, I aim to load a raw TCGA-style phenotype CSV, that cleans and standardises sample variables into six summary metrics that are used in table 1. 

**Functions include: **

Task 1a : load_and clean(path:str) -> pd.DataFrame 
- This reads the raw data, maps and cleans the 7 fields in the cohort. It works to drop duplicate sample_id rows and resets the row index and returns a data frame in which the columns are organised and ordered.

  
