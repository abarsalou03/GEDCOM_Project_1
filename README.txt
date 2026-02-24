Personalized Genealogical Report
Using Synthetic GEDCOM Files

Author: Alyson Barsalou

Project Overview

This project generates a personalized genealogical report from a synthetic GEDCOM file. The report parses structured genealogical data and produces:
- An individual summary table
- A family relationship table
- Generational summary counts
- A pedigree-style family tree diagram
- A timeline of births and marriages


The report is parameterized using Quarto, allowing it to automatically adapt to different GEDCOM files, individuals, and lineage branches without changing the core code.


Required Packages
- This project requires the following R packages:
- tidyverse
- kableExtra
- DiagrammeR


How the report work:
Step 1: Read and Parse the GEDCOM File
The GEDCOM text file is read in and converted into two structured tables:
- individuals (one row per person)
- families (one row per family unit)

Step 2: Relationship Helpers
Custom functions extract:
- Parents
- Spouses
- Children
- Birth year

Step 3: Branch and Generation Filtering
The report selects a subset of individuals based on:
- individual_id (root person)
- generations
- branch (all, paternal, maternal)

Step 4–6: Summary Tables
The report generates:
- Individual summary table
- Family relationship table
- Generational summary counts

Step 7: Pedigree Diagram
A parent → child tree is rendered using DiagrammeR.

Step 8: Timeline Visualization
Birth and marriage events are plotted chronologically.


To use this report with a newly generated fake GEDCOM file, generate the file outside of the Quarto report (using the Generate_GEDCOM.R script) and then update the report parameters accordingly.
Once the Generate_GEDCOM.R script is run once, a 'generate_branchable_gedcom' function will be created. Once this function is created, in the R Console run the GEDCOM generator function, such as: 
```
res <- generate_branchable_gedcom(
  out_path = "synthetic_branchable_v2.ged",
  generations = 5,
  siblings_per_generation = 1,
  start_year = 1998,
  seed = 99
)

res$root_id
```
Next, update the YAML parameters at the top of the Quarto document:
```
params:
  gedcom_path: "synthetic_branchable_v2.ged"
  individual_id: "@I1@"   # replace with res$root_id if different
  generations: 4
  branch: "all"
```
Then render the entire report again. The code will automatically parse the new GEDCOM file and regenerate all tables, diagrams, and visualizations


This project demonstrates:
- Parameterized reporting with Quarto
- Text parsing of structured genealogical data
- Data transformation using tidyverse
- Network visualization using DiagrammeR
- Chronological event visualization using ggplot2