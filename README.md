# Data Visualization Portfolio

Jeffrey Sirard<br>
Utica University<br>
DSC-563 - Data Visualization<br>
Professor Michael McCarthy<br>
Due Date: December 11th, 2026<br><br>
The purpose of this GitHub repository is to retain files & evidence for the DSC-563 final course project (Module 8).<br>
For questions, contact jasirard@utica.edu<br>

**Relevant Links**:

- GitHub Repository: https://github.com/jasirard/portfolio<br>
- GitHub Profile: https://github.com/jasirard<br>
- Tableau Evidence URL: https://public.tableau.com/app/profile/jeffrey.sirard/viz/JSirard-Tableau-Portfolio/ObesityDashboard<br>
- Tableau Profile: https://public.tableau.com/app/profile/jeffrey.sirard/vizzes<br>

**File & Evidence Directory**:

- _JSirard-Tableau-Portfolio.twbx_: Tableau packaged workbook used for CDC dataset analysis and final presentation.
- _PLACES_Local_Data.zip_: CDC "PLACES" dataset used for analysis and Tableau visualization.
- _DSC 563 Module 8 Presentation.pptx_: PowerPoint presentation used for DSC 563 Module 8 VoiceThread.
- _m8-dashboard.png_: Tableau dashboard serving as final portfolio.
- _m8-original-funding-priority-map.png_: Original version of funding priority map.
- _m8-original-prevalence-burden-scatter.png_: Original version of prevalence scatter plot.
- _m8-original-regional-distribution.png_: Original version of regional distribution.
- _m8-original-southeast-bar-chart.png_: Original version of southeast region bar chart.
- _m8-revised-funding-priority-map.png_: Revised funding priority map used in dashboard.
- _m8-revised-regional-distribution.png_: Revised regional distribution used in dashboard.
- _m8-top10-uncertainty-plot.png_: Uncertainty plot used in dashboard.
- _README.md_: This document!

**Dataset Summary** (CDC PLACES 2023):

**i. Basic Information**:
- Title: CDC PLACES 2023 County Data
- Columns: 22 
- Rows: 229,298 
- Units: Percentage (%)
  
**ii. Assessment & Handling of NULL Values**: 
- LocationName is NULL on the national "US" summary row (LocationID = "59"). 
- Data_Value_Footnote_Symbol and Data_Value_Footnote are NULL on standard county rows and populated only where estimates are suppressed or based on partial state reporting.
- Data values for Pennsylvania and Kentucky are NULL and treated as missing (i.e., PA & KY rows are ignored).
- All Tableau calculated fields exclude missing values using the NOT ISNULL function.
  
**iii. Data Preparation & Filters**:
- Excluded National Summary Row: [StateAbbr] != "US" prevents the U.S. total row from double-counting population or skewing county/state averages. 
- Isolated Prevalence Type: [DataValueTypeID] = "CrdPrv" separates crude prevalence from age-adjusted prevalence [AgeAdjPrv] so the two are never averaged together.
- Deduplicated Population Denominator: Weighted rates multiply [Data_Value] * [TotalPop18plus] strictly within a single [MeasureId] and [DataValueTypeID], so [TotalPop18plus] is counted once per county (i.e., dataset is long-form structure).

**iv. Derived Measures (Tableau Calculated Fields)**:
- [County Population]: Identifies [TotalPop18plus] by distinct [LocationID] (U.S. County).
- [Population Classification]: Categorizes [County Population] into "Rural" (<50k), "Suburban" (50k–250k), and "Urban" (>250k).
- [Obesity Prevalence]: Isolates [CrdPrv] by [CategoryID] = "OBESITY".
- [WR: Obesity Prevalence]: "Weighted Obesity Prevalence" measured by SUM([Obesity Prevalence] * [TotalPop18plus]) ÷ SUM([Obesity Prevalence]).
- [Estimated Obese Adults]: "Population Impact" measured by MIN([County Population]) * ([WR: Obesity Prevalence] ÷ 100).
- [Funding Priority Rank]: Categorizes counties using the following syntax:

  IF<br>
  RANK_PERCENTILE([WR: Obesity Prevalence]) > 0.75<br>
  AND<br>
  RANK_PERCENTILE([Estimated Obese Adults]) > 0.75<br>
  THEN "1st priority: High prevalence & impact"<br><br>
  ELSEIF<br>
  RANK_PERCENTILE([WR: Obesity Prevalence]) > 0.75<br>
  THEN "2nd priority: High prevalence only"<br><br>
  ELSEIF<br>
  RANK_PERCENTILE([Estimated Obese Adults]) > 0.75<br>
  THEN "High impact only"<br><br>
  ELSE "Low concern"<br>
  END
  
- [Funding Priority Rank Low CI]: Same workflow as above, but replacing [CrdPrv] with its associated [Low_Confidence_Limit].
  
**v. Data Source & Reuse Information**:
   - Data source: Centers for Disease Control and Prevention (CDC). (2026). PLACES: Local Data for Better Health, County Data 2023 release [Dataset]. U.S. Department of Health and Human Services.
   - URL: https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/h3ej-a9ec/about_data
   - Status: Last updated September 2026.
   - Reuse: Free public-domain access; Required attribution (credit CDC as the free source); No endorsement or alteration.
   - Note: Due to this dataset being model-based adult estimates, the CDC recommends against using this data to evaluate policies or programs and suggests avoiding time-series comparisons or rankings. For this portfolio, the dataset is being used for educational purposes only.
