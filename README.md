# Predicting Early School Leaving In The EU

PPOL 6803\
Data Science for Public Policy\
Georgetown University\
Fall 2026

**Team:** Grayson Chen, Ana Nenadic, Jonas Noel Wenner

**Website:** [jwenner03.github.io/Final-Data-Project](https://jwenner03.github.io/Final-Data-Project/)

## Question

The EU wants to reduce the proportion of 18 to 24 year olds who left school early to less than 9% by 2030. A person is classed as an **early leaver** if they are 18 to 24, have lower secondary education or less, and are not currently in education. Can we build models to identify early leavers, given some basic information on the individual and their parents, and the youth unemployment rate in their country? The models will be trained on rounds 5-10, 2010-2021, and evaluated on round 11, 2023.

## Data

| Data | Source | How It Gets Here |
|---|---|---|
| Survey of individuals, rounds 5 to 11 | European Social Survey (ESS) | You download it, see next section. **Not in repository** |
| Youth unemployment rate by country & year (`lfst_r_lfu3rt`) | Eurostat | Downloaded by `01-data-prep.qmd` with `eurostat` package |
| Official early leaver rates by country (`edat_lfse_14`) | Eurostat | Downloaded by `02-maps.qmd` with `eurostat` package |
| Country shapes for maps | Included in `eurostat` package | Nothing to download |

## Getting Survey File

ESS asks that data not be redistributed, so survey file is not on GitHub.

1. Make a free account on [ESS Data Portal](https://www.europeansocialsurvey.org/data-portal) & log in.
 2. Open **Datafile Builder (Wizard)**. Select rounds 5 to 11 and all countries, select 27 variables.* Download survey dataset as `.csv` file.
3. Rename the survey file as `ESS_subset_data.csv` and save it in a folder called `data` inside project folder.

*File should have 40 variables in total, in which 27 of them should be selected manually from the following categories.
- First 13 as below will be included in the dataset by default, which identify file, round, person & country, and hold weights & sample design
```
name essround edition proddate idno cntry dweight pspwght pweight anweight prob stratum psu
```
- Select below 3 under "**Gender, age and household composition**"
```
hhmmb gndr agea
```
- Select below 6 under "**Subjective well-being, social exclusion; religion; perceived discrimination; national and ethnic identity**":
```
blgetmg brncntr ctzcntr facntr health mocntr
```
- Select below 14 under "**Socio-demographic profile, including: type of area, education and occupation, union membership, income, marital status**"
```
domicil edctn eduyrs eisced eiscedf eiscedm emprf14 emprm14 hincfel hinctnta mnactic occf14b occm14b pdwrk
```
- Select below 2 under "**Region**"
```
region regunit
```
- Select below 2 under "**Administrative variables; interview time, administration of split ballot**"
```
inwyys mode
```
Our file has 351,023 rows. Editions: ESS5 3.6, ESS6 2.7, ESS7 2.3, ESS8 2.3, ESS9 3.3, ESS10 3.3 (self-completion file 3.2), ESS11 4.2.

## How To Run

Firstly, you need: R (4.1 or newer) & RStudio with Quarto.

1. Open `Final-Data-Project.Rproj` in RStudio.
2. Install packages, once:

   ```r
   install.packages(c("tidyverse", "eurostat", "sf", "tidymodels",
                      "kknn", "glmnet", "rpart", "knitr"))
   ```

3. Put survey file in `data/` (see above).
4. Render pages in order below.

| Order | Page | Reads | Saves |
|---|---|---|---|
| 1 | `01-data-prep.qmd` | `data/ESS_subset_data.csv`, Eurostat | `data/ess_clean.rds` |
| 2 | `03-models.qmd` | `data/ess_clean.rds` | 5 tables in `results/`, 2 charts in `figures/` |
| 3 | `02-maps.qmd` | `data/ess_clean.rds`, `results/test-by-country.csv`, Eurostat | 7 charts & maps in `figures/` |
| 4 | `index.qmd` | Pictures in `figures/` | Paper |

Models page comes before charts page because map of model errors uses its results. `results/` & `figures/` are in repository, so `index.qmd` renders without survey file.

## Files

| File | What It Is |
|---|---|
| `index.qmd` | Research paper: question, data, descriptive results, methods, results, discussion |
| `01-data-prep.qmd` | Data preparation: reads survey file, adds youth unemployment, builds early leaver column, saves clean file |
| `02-maps.qmd` | Charts & maps: early leaving over time, by country, by father's education & by gender; comparison with official rates; map of model errors |
| `03-models.qmd` | Models: elastic net, k-nearest neighbors & decision tree, tuned on time-ordered folds, tested on round 11 |
| `index.html`, `01-data-prep.html`, `02-maps.html`, `03-models.html` | Rendered pages that GitHub Pages shows as website |
| `figures/` | Charts & maps saved by pages 02 & 03 |
| `results/` | Tables saved by models page |
| `project-proposal.qmd`, `project-proposal.pdf` | Team proposal (source & rendered) |
| `Presentation.pptx` | Presentation slides for the project |
| `final_data_project_prep.qmd` | First draft of data preparation, replaced by `01-data-prep.qmd` |
| `03-models_files/` | Pictures kept from last render of models page |
| `Final-Data-Project.Rproj` | RStudio project file |
| `.gitignore` | Files Git leaves out, including `data/` |
