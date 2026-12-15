# Crime in the City of Los Angeles: A Visual Analytics Study

Group project for the Visual Analytics course at Johannes Kepler University Linz (JKU).
I carried about 70% of the analysis and visualization work, and my on-site presentation was voted best in class.

**Tools:** Python, pandas, GeoPandas, matplotlib, seaborn, Plotly

---

## The question

Where in Los Angeles is crime most concentrated once you account for population, and how do crime patterns relate to income and to who the victims are?

## Data

| Source | Content |
|---|---|
| [LAPD Crime Data, 2020 to present](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8) | ~880K incident records, 28 columns |
| [Median Household Income by Council District](https://controllerdata.lacity.org/dataset/Median-Household-Income-by-Council-Districts/khbi-qsyb) | Income for 15 council districts |
| [Population by Council District](https://controllerdata.lacity.org/dataset/Population-by-Council-Districts/2ybs-mbdp) | Population for 15 council districts |

**The integration problem:** crime is recorded by 21 LAPD police divisions, while income and population are published by 15 city council districts. The two geographies don't line up. I built a crosswalk from the LAPD reporting-district and council-district shapefiles to map every incident to a council district, so that crime could be joined to income and population.

## Method

1. **Cleaning:** dropped columns that were mostly missing, imputed the rest, parsed dates, and removed invalid victim-sex codes
2. **Spatial join:** mapped police divisions to council districts with GeoPandas
3. **Normalization:** compared crime **per capita** rather than raw counts, so large districts aren't penalized for size
4. **Analysis:** per-capita rankings, choropleth maps, income-crime regressions, and a comparison of victim shares with population shares

## Key findings

**1. Hollywood is not the safest area.** It ranks 5th highest of the 21 divisions in crime per capita. Central and Rampart are far ahead of every other division.

![Crime rate per capita by division](images/crime_rate_per_capita.png)

**2. Income matters for violent crime, not for crime overall.** Total crime shows no clear relationship with district income. Aggravated assault, however, falls noticeably as median household income rises.

![Household income vs aggravated assault](images/income_vs_aggravated_assault.png)

**3. Victim shares mostly track population shares, with one clear exception.** Black residents make up roughly 9% of the population but about 18% of victims.

![Population share vs victim share](images/population_vs_victim_share.png)

## Reading data responsibly

For the course's "black hat" exercise, we built a deliberately misleading pie chart suggesting that Hispanic/Latino residents are the most frequent victims of crime. That reading ignores base rates: Hispanic/Latino residents are 48.1% of LA's population, so their victimization rate relative to population is actually *lower*. The exercise shows why I always check the denominator before drawing a conclusion.

## Limitations

- The income analysis covers only **15 districts**, so the regressions are descriptive associations, not causal estimates.
- The district-level population figures are estimates and may be overstated.
- Crime reports are transcribed from paper records, so some fields contain errors.

## Repository contents

| File | Description |
|---|---|
| `submission_01_proposal` | Research questions and hypotheses |
| `submission_02_intermediate` | Per-capita rankings, map, and gender analysis |
| `submission_03_final` | Income correlation, victim demographics, black hat visualization |
| `Visual Analytics Presentation cyan crabs.pptx` | Final presentation slides |
| `VideoPresentation.mov` | Recorded presentation (~5 min, English) |

Each notebook also has an HTML export for viewing without Jupyter. The raw crime CSV is too large for GitHub; download it from the LAPD link above.

## Team

Ping Chih Tsai (lead, ~70%) · Fahmi Chammas · Suzana Božanić

**Contact:** Ping Chih Tsai, pingchihtsai@outlook.com
