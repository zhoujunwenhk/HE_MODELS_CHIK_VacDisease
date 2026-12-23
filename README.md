# Health-economic burden of chikungunya infection and potential cost-effectiveness of preventive vaccination in 31 countries: a modelling study

## 1. Overview

This repository contains example R scripts and a sample dataset from a modelling study assessing the health and economic burden of chikungunya (CHIKV) infection and the potential health and economic benefits of preventive vaccination across 31 countries.

The modelling framework consists of six main components, covering the estimation of CHIKV vector suitability, CHIKV suitability, force of infection (FoI), infection incidence, and the health and economic impact of vaccination.

The primary purpose of sharing these materials is to ***help researchers to understand and adapt the decision-analytic model for their own analyses***, particularly when new or alternative input data become available.

## 2. Modelling framework and corresponding scripts

The model framework consists of six components (corresponding source / script):

1. Global CHIKV vector suitability was estimated using both random forest and boosted regression trees (BRT), vector occurrence data and environmental covariates. *(The corresponding scripts are not included in this repository, but the statistical approaches are similar to those implemented in Script 1.)*
2. Global CHIKV suitability was estimated using BRT, recorded disease occurrence data and environmental covariates. *(Script: `script1_estimate CHIKV suitability.R`)*
3. Historical patterns of the force of infection (FoI) in different areas of the world, estimated from seroprevalence data, were taken from [Kang et al](https://pubmed.ncbi.nlm.nih.gov/38342105/).
4. The relationship between suitability and FoI was estimated using a logistic growth model. *(Script: `script2_predict foi and incidence.R`)*
5. This relationship and estimates of the population at risk, derived from antibody prevalence estimates and a temperature-based mask to exclude areas deemed unlikely suitable for sustained mosquito survival and virus replication, were used to project average annual CHIKV infection incidence forward in time from 2025 to 2050. *(Script: `script3_project annual infection.R`)*
6. A decision-analytic model was used to estimate country-specific health-economic outcomes of CHIKV infection with and without CHIKV vaccine administration. *(Script: `script4_estimate health economic burden and vaccine impact.R`)*

## 3. Running the health-economic model

### 3.1. Datasets

#### Scripts 1–3: Suitability, FoI, and incidence estimation

The input datasets required to run Scripts 1–3 are not included in this repository because of:

1. **Large data requirements**
2. **High computational demands**

The scripts are provided to illustrate the modelling approaches used in the study.

#### Script 4: Health-economic burden and vaccine impact

For Script 4, we provide a minimum required dataset containing the parameters for the 1,000 probabilistic sensitivity analysis (PSA) iterations used in the original study. Because the estimated infections for all 1,000 iterations are very large, only 10 iterations of estimated infections are included in the sample dataset; the full set is provided separately in `data_inf_full.RData`.

The sample dataset is intended to allow researchers to:

- Understand the structure and implementation of the decision-analytic model.
- Run the model using a manageable set of sample inputs.
- Explore how epidemiological, economic, and vaccination-related parameters are incorporated into the analysis.
- Adapt the model to conduct their own analyses using new or alternative input data.

**The main objective of sharing these materials is to facilitate the reuse and adaptation of the decision-analytic model.**

### 3.2. Steps to run the model

**Step 1. Download the required files**

Download the following two files and save them in the same folder:

- `script4_estimate health economic burden and vaccine impact.R`
- `data_script4.RData` (sample dataset; sufficient to understand the logic of the code)

Optionally, also download `data_inf_full.RData` and save it in the same folder. This dataset enables the full analyses; however, it is large, and running the full analyses may take about one day on a computer with 32 GB of RAM.

**Step 2. Open the R script**

Open `script4_estimate health economic burden and vaccine impact.R` in R or RStudio.

**Step 3. Set the working directory**

Set the working directory to the folder containing both the R script and the sample dataset.

**Step 4. Install the required package**

We have aimed to minimise the number of external R packages required to run the model. At a minimum, users need to install the `tidyverse` package (version 2.0.0).

**Step 5. Run the model**

Execute the script sequentially, line by line, to understand the different modelling components and how the input data are used to estimate health-economic outcomes.

Researchers familiar with the model structure may also modify the script to incorporate their own input data, assumptions, or vaccination scenarios.

### 3.3. Description of the sample input datasets

The file `data_script4.RData` contains the sample input data required to run Script 4.

#### Datasets overview

| Dataset | Description |
|---------|-------------|
| `ana_eco_country.rds` | List of country-specific economic parameters that remain constant across calendar years, ages, and sexes. Countries are identified using ISO3 3166-1 alpha-3 codes. |
| `ana_eco_country_year_sg.rds` | List of country-specific economic parameters that vary by calendar year, age group, and/or sex. Age groups are coded as 1 = 0–9 years, 2 = 10–19 years, …, 8 = 70–79 years, and 9 = 80 years and above. |
| `ana_epi_inf.rds` | Table of estimated numbers of CHIKV infections by age group, sex, country, and calendar year for each of the 10 sampled PSA iterations. (The full set of 1,000 PSA iterations is available in `data_inf_full.RData`.) |
| `ana_epi_ly.rds` | Table of life expectancy by age group, sex, country, and calendar year. |
| `ana_epi_oth.rds` | Other epidemiological parameters by age group and sex for each PSA iteration, including the probability of clinical events (e.g. symptomatic infection and severe symptoms), symptom duration and disability weights. |
| `ana_pop.rds` | Table of population sizes by single year of age, sex, country, and calendar year. |
| `ana_scn.rds` | List of vaccination scenario parameters, including the number of individuals vaccinated by age group, sex, country, and calendar year, and the assumed vaccine efficacy across 22 scenarios. Further details are provided below. |

Running the full analyses requires the full set of 1,000 PSA iterations of estimated infections (`ana_epi_inf.rds`) and may take many hours of simulation. To avoid downloading a large dataset and long waiting times, `data_script4.RData` includes `ana_epi_inf.rds` with only 10 PSA iterations. The full `ana_epi_inf.rds` dataset is available by downloading `data_inf_full.RData` and loading it with:

```r
load("data_inf_full.RData")
```

#### Vaccination scenarios (`ana_scn.rds`)

The model evaluates **22 vaccination scenarios**, including one scenario without vaccination and 21 scenarios representing combinations of three vaccine efficacy assumptions (90%, 70%, and 50%) and seven vaccination strategies.

The seven vaccination strategies comprise:

- **Population-wide vaccination campaigns:** Three scenarios targeting 10%, 20%, and 50% population coverage, respectively.
- **Routine vaccination:** One scenario involving routine vaccination.
- **Combined vaccination strategies:** Three scenarios combining routine vaccination with population-wide campaigns targeting 10%, 20%, and 50% population coverage, respectively.

The corresponding scenario numbers are shown below.

| Vaccination strategy | 90% efficacy | 70% efficacy | 50% efficacy |
|---|---|---|---|
| No vaccination | Scenario 1 | Scenario 1 | Scenario 1 |
| Population-wide campaign, 10% coverage | Scenario 2 | Scenario 9 | Scenario 16 |
| Population-wide campaign, 20% coverage | Scenario 3 | Scenario 10 | Scenario 17 |
| Population-wide campaign, 50% coverage | Scenario 4 | Scenario 11 | Scenario 18 |
| Routine vaccination | Scenario 5 | Scenario 12 | Scenario 19 |
| Routine + population-wide campaign, 10% coverage | Scenario 6 | Scenario 13 | Scenario 20 |
| Routine + population-wide campaign, 20% coverage | Scenario 7 | Scenario 14 | Scenario 21 |
| Routine + population-wide campaign, 50% coverage | Scenario 8 | Scenario 15 | Scenario 22 |

*Note: Scenario 1 represents the common no-vaccination comparator and is independent of the vaccine efficacy assumption.*

#### Adapting the input datasets

Together, these datasets provide the epidemiological, demographic, economic, and vaccination-related inputs required by the decision-analytic model.

Researchers wishing to apply the model to other geographical settings, incorporate updated epidemiological or economic estimates, or evaluate alternative vaccination strategies can replace or modify the relevant input datasets.

### 3.4. Interpretation and reuse

Users are strongly encouraged to consult the accompanying publication for a detailed description of the modelling framework, methodological assumptions, parameter estimation, and interpretation of results.

The publication provides important context for understanding how the different modelling components are linked and how the decision-analytic model estimates the health-economic burden of CHIKV infection and the potential impact of vaccination.

The materials provided in this repository are intended to promote **methodological transparency, model understanding, and reuse of the decision-analytic framework for new research questions and datasets**.

Users should note that results generated using the sample dataset (from `data_script4.RData`) may differ from those reported in the publication because only 10 PSA iterations are provided. Analyses intended to produce robust estimates of uncertainty should use an appropriate number of PSA iterations.

## 4. Publication

Zhou J, Salant N, Radoykova HS, Messina J, Wint W, Longbottom J, Holohan KM, Dinkel KA, Sytsma MLT, Torkelson AA, Cavalcanti LPG, Hollingsworth TD, Lord J, Smith DRM, Pouwels K. Health-economic burden of chikungunya infection and potential cost-effectiveness of preventive vaccination in 31 countries. 2026. medRxiv. <https://www.medrxiv.org/content/10.1101/2025.09.26.25336724v2>
