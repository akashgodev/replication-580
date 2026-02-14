# Replication: Gendered Language on the Economics Job Market Rumors Forum

**Author:** Akash Goda
**Course:** Econ 580 (Spring 2026)
**Assignment:** Replication Exercise 2

## Overview
This repo contains the replication code for the findings of **Wu (2018)** (*AEA Papers and Proceedings*) and the expanded **Wu (2020)** (*Review of Economics and Statistics*) using Python.

The project replicates summary statistics of posts by gender and job rank, quantifying the gap in "Academic" vs. "Personal" terms between genders, the volume of new threads over time, identifying the top words most predictive of female vs. male posts.

In addition to the replication, this project extends the analysis by training a Random Forest  to predict gender based on post text. Method is comparing a non-linear ensemble method (Random Forest) against the baseline linear method (LASSO). Random Forest achieved lower accuracy (76.9%) compared to LASSO (96.1%). Penalized linear models are superior for interpreting high-dimensional, sparse text data where directional sentiment is key.

## Repository Structure
* `wu2018_replication.py`: The complete Python script used to run the analysis, clean data, and generate figures.
* `output/`: Folder containing generated figures and tables (e.g., `figure1_lasso_coefficients.png`).
* `Replication_Report_Goda.pdf`: (Optional) The final written report.

## Data Availability
The data for this project was obtained from the **Harvard Dataverse** replication package for *Wu (2020)*.
* **Source:** [Replication Data for: Gender Bias in Rumors among Professionals](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/2J3U2P)
* **Note:** The raw data files are not included in this repository due to size constraints (>400MB).

## Requirements
To run the code, you need Python 3.x and the following libraries:
```bash
pip install pandas numpy scikit-learn matplotlib
