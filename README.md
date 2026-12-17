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

**Notebook 2: p53 analysis**

This analysis observes the single gene expression of AEN across TCGA tumour types: normal vs tumour tissue. It also observes the TP53 mutation through wild type and mutation tumour samples. 
These columns are a representation for single sample for p53: `sample_id`, `patient_id`, `cancer_type`, `group` (`tumour` or `normal`), `tp53_status` (`MUT`, `WT`, or `NaN`), `tp53_cn`, `gene_cn`, and `log2_tpm`.

Overview of tasks 2,3 and 4: 
'expression_by_cancer_type(expr)` | Summarises tumour-only expression in descending order by cancer type (BRCA) 
'compare_groups (expr, group_col, group_a, group_b)'- Stats test Mann Whitney U comparison.
Counts, medians, differences, p-value and significant values were also observed here.
'plot_comparison(expr,gene, cancer_type)' - A box plot looking at TP53 WT tumour, MUT tumour and Normal tissue using matplotlib.figure
Lastly, a 'run_analysis(expression_path, gene, cancer_type)' - produced an end summary run from a CSV file containing the verdict which determines if p53 is a target gene, a proliferation gene or neither. 

**From my analysis:**
AEN expression had a high expression outliers which made Mann Whitney U test appropriate to use instead of a t-test 
The Verdict produced was down as the switch that is turned on by p53 is gone, producing a direct gene. 

**Results Produced Below:**

{'gene': 'AEN',
 'cancer_type': 'BRCA',
 'n_samples': 4935,
 'landscape_top': 'COAD',
 'tumour_vs_normal': {'n_a': 1092,
  'n_b': 179,
  'median_a': 3.3321,
  'median_b': 2.6208,
  'difference': 0.7113,
  'p_value': 3.245410239901222e-43,
  'significant': True},
 'tp53': {'n_a': 261,
  'n_b': 524,
  'median_a': 3.2405,
  'median_b': 3.3464,
  'difference': -0.1059000000000001,
  'p_value': 0.022381325015109782,
  'significant': True},
 'verdict': 'down'}
