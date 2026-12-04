# DIG Trial Shiny Dashboard

## Project Overview

This project is an interactive R Shiny dashboard developed to explore data from the Digitalis Investigation Group (DIG) clinical trial.
The dashboard allows users to examine patient characteristics, clinical outcomes, survival probabilities, and blood pressure relationships.

**Live App:** https://caggls-vivek-patil.shinyapps.io/DIG_Shiny_App_Vivek_Maithily/

## Technologies Used

- R
- Shiny and shinydashboard
- tidyverse and ggplot2
- survival
- plotly

## Dashboard Features

### 1. Overview
Displays the total number of selected patients, mortality rate, hospitalization rate, and treatment group distribution.

### 2. Baseline Characteristics
Allows users to compare age, BMI, systolic and diastolic blood pressure, creatinine, and potassium levels using boxplots and summary statistics.

### 3. Clinical Outcomes
Displays mortality, hospitalization, cardiovascular disease, and worsening heart failure using proportional bar charts and outcome count tables.

### 4. Survival Analysis
Uses Kaplan–Meier survival estimates to display cumulative mortality risk over time and a yearly milestone table.

### 5. Blood Pressure Analysis
Explores systolic and diastolic blood pressure using scatter plots, optional linear trend lines, and correlation tables.

## Interactive Filters

Users can filter patients by treatment group, age range, and sex.

## How to Run

1. Open the project in RStudio.
2. Install the required R packages: `shiny`, `shinydashboard`, `tidyverse`, `plotly`, and `survival`.
3. Set the working directory to `DIG_Shiny_App`.
4. Run `app2_Vivek.R`.
The dataset must be available at `data/DIG.csv` relative to the working directory.

## Team Collaboration
The dashboard was developed collaboratively using Git and GitHub, with incremental commits documenting contributions.
## Data Note
Some variables in the dataset were permuted within treatment groups for privacy. Relationships between patient characteristics should therefore be interpreted cautiously.
