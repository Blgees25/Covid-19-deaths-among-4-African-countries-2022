# Covid-19-deaths-among-4-African-countries-2022
Analysis of Covid-19 deaths among Sudan, Kenya, Egypt, and South Africa during 2022.
Covid-19 was a global pandemic that resulted in a large number of deaths. This project analyzes data on daily confirmed deaths per million people among Sudan, Egypt, Kenya, and South Africa during the year 2022. Each step in this project is designed to answer the following questions:
- Which country recorded the highest number of daily confirmed deaths per million people in 2022?
- Which months in 2022 experienced the highest mortality flow, and did waves overlap?

## Data:
- Data Source: Our World in Data - Covid-19 Deaths
- Measure used: Daily new confirmed COVID-19 deaths per million people
- Using New deaths per million people makes the comparison between the four countries based on a standardized rate per million people, taking into account the differences in population sizes.
- Sample Size: 1460 recods

## Cleaning decisions:
- The dataset of the 4 countries extracted from the original dataset using filter, This result in 1460 records saved in a separate worksheet.
- A Source Raw ID column was added to the (CLEANED DATA) sheet so every cleaned record can be traced back to its exact row in the extracted source data (DATA EXTRACT) and verified after sorting or filtering.
- New deaths (per 1M) column formatted as Numeric values so calculations can be done accurately without text formatting issues.
- There are cells with zero values, (372 Total) distributed across the four countries, which are valid for analysis and represent days when no deaths were recorded, and they don’t mean there was an error in data collection.
- No duplicates, empty, or negative values.
  
## Analysis Results:
- The total number of recorded deaths per 1 million people for the 4 countries during 2022 were 255.71. South Africa shows the highest deaths record across all countries with sum of 187.72 deaths per 1 M.
- Sudan came next to South Africa with sum of 33.92 deaths per 1 M, followed by Egypt with sum of 28.11 deaths per 1 M.
- Kenya recorded the lowest number with sum of 5.96 deaths per 1 M.
- January, February, and March recorded the highest total number of deaths per million people in the four countries during 2022, with a total of 207.97 deaths, which represents 81.3% of the total number of deaths in 2022.
- South Africa recorded its highest death peak in February with sum of 70.35 deaths per 1 M (37.8% of total deaths).
- Sudan recorded its highest death peak in March with sum of 20.30 deaths per 1 M (59.8% of total deaths).
- Egypt recorded its highest death peak in February with sum of 12.86 deaths per 1 M (45.7% of total deaths).
- Kenya recorded its highest death peak in January with sum of 3.78 deaths per 1 M (63.4% of total deaths).
-  August, September and October recorded the lowest total number of deaths per million people in 2022, with total of 5.89 deaths per million (2.3% of total deaths).
- South Africa recorded its lowest death peak in September with sum of 1.4 deaths per 1 M (0.7% of total deaths).
- Sudan recorded its lowest death peak in September with sum of 0.02 deaths per 1 M (0.6% of total deaths).
- Egypt recorded its lowest death peak in November with 0 total death records whereas Kenya recorded its lowest death peak in June with sum of 0.01 deaths per 1 M (0.2% of total deaths) by contrast, the combined four-country lowest 3 months based on the four countries aggregate total.

## Results Interpretation & Data Limitations
 Although South Africa recorded the highest new deaths per million people (187.72 deaths per million people ,73.4% of total deaths) among the four countries out of a combined total of 255.71 new deaths per million (Sudan 33.92 deaths per million people, Egypt 28.11 deaths per million people and Kenya 5.96 deaths per million people) in the comparison during 2022, these figures should be interpreted cautiously rather than treated as confirmed or exhaustive totals. Diagnostic approaches and testing capacity vary across countries and regions, some areas rely more heavily on symptom-based assessment and preliminary screening when confirmatory testing is limited or unavailable, while others make broader use of confirmatory molecular testing (such as RT-PCR). Consequently, reported figures are likely underestimates and actual mortality may be higher. In addition, recorded deaths depend on actual case and death reporting, including whether home deaths are captured in official surveillance.
On the other hand, across all four countries combined in 2022, deaths hit their peak in the early months mainly February, January, and March (totaling 207.97), then dropped noticeably later in the year, with the lowest three months being September, August, and October (totaling 5.89). The lowest months can vary by country (like November at 0.00 in Egypt and June at 0.01 in Kenya). These monthly differences show the wave and seasonal dynamics, plus the chance of reporting delays or backdated updates.
  
## Charts:

- Total COVID-19 Deaths Per 1M by Country:
  A graphical analysis of the total deaths in the four countries for 2022, showing the variation in the number of deaths between them.
  
  <img width="787" height="360" alt="Total COVID-19 Deaths Per 1M by Country" src="https://github.com/user-attachments/assets/286c1c73-95de-4b1b-8a2b-14846a6257d8" />


  
- Monthly COVID-19 Deaths per 1M by Country:
  Combined monthly total of new deaths per million people across South Africa, Sudan, Egypt, and Kenya in 2022, highlighting the peak (Feb 93.84, Jan 74.39, Mar 39.74) and the sharp decline (Sep 1.50, Aug 2.15, Oct 2.24).
  
    <img width="942" height="392" alt="Monthly COVID-19 Deaths per 1M by Country" src="https://github.com/user-attachments/assets/03350dd6-6043-4ca8-96b5-ccbb963999da" />

## Recommendations:
 Given the huge differences in new death rates (per million) between South Africa (187.72 per million; 73.4% of the total for the four countries) and Sudan (33.92), Egypt (28.11), and Kenya (5.96), it's better to focus on expanding access to confirmed testing (like RT-PCR) in countries and areas with lower coverage, making sure all deaths are recorded both inside and outside hospitals (including home and community deaths), and also standardize reporting methods and link hospital records with official death records to improve the accuracy of comparisons later on.
 On the other hand, since deaths were concentrated at the beginning of 2022 (Jan–Mar) and then decreased later (Aug–Oct), it's best to combine testing readiness, hospital capacity, and early warning with basic prevention methods like boosting vaccination for the most vulnerable, improving ventilation indoors, sticking to preventive and hygiene practices, and ramping up protection during peak transmission while continuing regular monthly reporting all year to clearly distinguish between actual declines and delayed data.

### Repository Structure:
- README.md: Project overview, Data, cleaning decisions, analysis results, limitations, charts and recommendations.
- covid.csv: Original dataset downloaded from Our World in Data.
- covid.xlsx: Initial workbook.
- covid.xslx: cleaned data, pivot tables and pivot charts.
