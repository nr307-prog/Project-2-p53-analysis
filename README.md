# Project-2-p53-analysis
Decide whether that gene's expression responds to loss of p53 function in human tumours — and if so, in which direction.

Notebook 1- load and clean data: 
In this notebook, I aim to load a raw TCGA-style phenotype CSV, that cleans and standardises sample variables into six summary metrics that are used in table 1. 

**Task 1a : load_and clean(path:str) -> pd.DataFrame**
- This reads the raw data, maps and cleans the 7 fields in the cohort. It works to drop duplicate sample_id rows and resets the row index and returns a data frame in which the columns are organised and ordered.
- Variables such as 'vital_clean' allow for the messy data to be revised and provides, consistent capitalisation and removal of whitespace.
- Return function is important for organising the dataset in sample_id

 **Task 1b - describe_cohort**
 
  In this section, the cleaned dataframe is returned by load_and_clean and produces a dictionary of the summary metrics of Cohort Table 1
  n_patients and n_samples are different because patients have a unique barcode however they may have submitted multiple samples. This helps to make the data produced easier to read and understand.
- The columns are produced in order of output, source raw column and its type. (can be observed in cohort table 1 in colab)

- return {
      "n_patients": int(clean["patient_id"].nunique()),
      "n_samples": int(len(clean)),
      "n_tumour": int(clean["is_tumour"].sum()),
      "n_normal": int(len(clean) - clean["is_tumour"].sum()),
      "median_followup_years": float(clean["followup_years"].median()),
      "n_deceased": int((clean["vital_status"] == "Dead").sum()),
  }

  **Sample_types mapping**
  This is how the sample types were mapped by connecting the numeric code to the correct sample type in the dataset
  
  SAMPLE_TYPES = {
    "01": "Primary Tumor",
    "06": "Metastatic",
    "11": "Solid Tissue Normal",
}

Sentinels were essential to convert before calling pd.to_numeric
Float dtype for followup_years keep float64 numeric even when values are missing 
It was important for the sample_type_code to be normalised to two digit mapped strings before it is mapped in SAMPLE_TYPES

**End Result:**

my_cohort = describe_cohort(clean)

print("BRCA Cohort Table 1 Values")
for key, val in my_cohort.items():
    print(f"{key}: {val}")

#Output: 
BRCA Cohort Table 1 Values
Patients: 1093
Samples: 1212
Tumour: 1099
Normal: 113
Median follow up years: 2.5
Deceased: 198
