# Los-Angeles-Crime-Analysis
## Project Overview
Los Angeles Crime Analysis (2020–2025) is a data-driven project that explores crime patterns across Los Angeles using Power BI and Excel. The goal is to uncover actionable insights that can support law enforcement agencies, policymakers, and community leaders in making informed decisions about public safety.

## 📊 Objectives
- Analyze crime trends by **hour, day, and month**
- Identify **high-crime areas** across Los Angeles
- Examine the **most frequent crime types**
- Understand **victim demographics** (age, sex, race)
- Explore **yearly crime trends** from 2020 to 2025

## Tools
- Excel Power Query - Data Cleaning
[Download here](https://data.lacity.org/api/views/2nrs-mtv8/rows.csv?accessType=DOWNLOAD)
 - Power BI - Creating report and visualizations

 ### Data Cleaning and Preparation
The dataset was cleaned and transformed using Power Query in Power BI. Key steps included:

1. **Column Renaming** for clarity (e.g., `Date Rptd` → `Date_Reported`)
2. **Date & Time Formatting**: Converted time values like `845` to `08:45 AM`
3. **Handling Missing Values**: Replaced nulls in `Victim_Sex` and `Victim_Race` with `"Unknown"`
4. **Standardizing Codes**:
   - Gender: `M` → `Male`, `F` → `Female`, `X` → `Unknown`
   - Race: `B` → `Black`, `H` → `Hispanic/Latino`, etc.
5. **Age Grouping**: Created categories like `Child`, `Teen`, `Adult`, `Elderly`
6. **Temporal Features**: Extracted `Day of Week`, `Month`, and `Year`
7. **Removed Duplicates** and unnecessary helper columns
8. **Loaded Clean Data** into Power BI for visualization

   <img width="1920" height="1080" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/96da3800-a4b5-4907-9c29-cf482a701b9d" />


   
## 🔍 Key Insights  
- Over **1 million crime victims** recorded
- **Average victim age**: 39.5 years

  <img width="1920" height="1080" alt="Screenshot (92)" src="https://github.com/user-attachments/assets/69d4cfa4-f37e-4340-973d-67eb5b833f14" />

- Crimes peak between **12 PM and 6 PM**, especially on **Fridays and Saturdays**
<img width="1920" height="1080" alt="Screenshot (91)" src="https://github.com/user-attachments/assets/e5e82d90-2543-447a-8ced-99031b8ae7cb" />

  
- Top crime areas: ** Central, 77th Street, Southwest, Pacific**

  <img width="1920" height="1080" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/a47043f2-482a-4beb-ba34-d3076c7f6e1b" />

- Most common crimes: **Vehicle Stolen, Battery, Burglary, Petty Theft**
- Victims are predominantly **Hispanic/Latino and Black/African American**
 

## Recommendations
- Increase Police Presence During Peak Crime Hours
Why: Most crimes occur between 12 PM and 6 PM, especially on Fridays and Saturdays.
Action: Deploy more patrol units and community officers during these high-risk periods to deter criminal activity and respond faster.

- Target High-Crime Areas for Intervention
Why: Areas like 77th Street, Southwest, and Pacific divisions consistently report the highest crime rates.
Action: Allocate more resources, surveillance, and community outreach programs in these hotspots to reduce crime incidence.

- Focus on Property Crime Prevention
Why: The most frequent crimes include battery, burglary, petty theft, and vandalism.
Action: Launch public awareness campaigns on theft prevention, improve street lighting, and encourage neighborhood watch programs.

- Leverage Predictive Policing Tools
Why: Year-over-year trends and time-based patterns suggest predictable spikes in certain crime types.
Action: Use historical data to forecast and proactively prevent crime through strategic planning and resource deployment.

## Limitations
### While cleaning and preparing the dataset, several data quality issues were identified:

- Missing Values: The Victim_Sex and Victim_Race columns contained nulls and ambiguous codes. These were replaced with "Unknown" to preserve completeness.

- Invalid Age Entries: Some records had age values of 0 or negative numbers, which are unrealistic. These were converted to "Unknown" in the age group classification.

- Data Simplification: Race and gender codes were standardized into readable labels, which may obscure nuanced reporting categories used by law enforcement.

  ## 👤 Author
**Oluboyo Olawale Praise** 
[GitHub Profile](https://github.com/Olawale909)
