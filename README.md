# Student Performance Analysis

## Project Overview

This project explores students' academic performance using the Student Performance Dataset obtained from the UCI Machine Learning Repository. The dataset contains academic records and selected demographic, family and school-related information for 395 students.

The analysis was conducted using Google Sheets to examine students' final grades, compare academic performance across selected categories and investigate relationships between academic and background variables.

The project demonstrates the application of descriptive statistics, comparative analysis, correlation analysis and data visualisation to educational data.

## Project Objectives

The main objectives of this analysis were to:

- Examine the overall distribution of students' final academic grades.
- Investigate differences in academic performance across gender and school categories.
- Examine the relationship between parental educational background and students' final grades.
- Investigate the relationship between student absenteeism and final academic performance.
- Examine the relationship between first-period grades (G1) and final grades (G3).
- Present findings through appropriate tables and visualisations.
- Identify limitations and provide evidence-based recommendations.

## Tools and Techniques

**Tool:** Google Sheets

**Functions used:**
- `AVERAGE`
- `MEDIAN`
- `MODE`
- `MAX` and `MIN`
- `AVERAGEIF` and `AVERAGEIFS`
- `COUNTIF`
- `CORREL`
- `STDEV`

**Visualisation techniques:**
- Column charts for category comparisons.
- Scatter plot for examining the relationship between G1 and G3.

## Key Findings

### 1. Overall Academic Performance
- Number of students: 395
- Average final grade: 10.42 out of 20
- Median: 11
- Mode: 10
- Sample standard deviation: 4.58

### 2. Academic Performance by Gender
- Male students recorded an average final grade of 10.91.
- Female students recorded an average final grade of 9.97.

### 3. Academic Performance by School
- GP recorded an average final grade of 10.49.
- MS recorded an average final grade of 9.85.

### 4. Parental Educational Background
- Students whose mothers had higher education recorded an average final grade of 11.76.
- Students whose fathers had higher education recorded an average final grade of 11.36.
- The results showed differences in average grades across parental education categories.

### 5. Relationship Between G1 and G3
- The correlation coefficient was 0.80.
- This indicates a strong positive relationship between first-period grades and final grades.

### 6. Student Absenteeism
- Low absence group (0–5): average grade of 10.17.
- Moderate absence group (6–10): average grade of 11.40.
- High absence group (11 or more): average grade of 10.15.

## Recommendations

Based on the findings, the project recommends:

- Monitoring students' academic performance from the early stages of the academic period.
- Investigating the factors contributing to poor academic performance.
- Providing targeted academic support based on students' individual needs.
- Evaluating the effectiveness of academic interventions.
- Further investigating the influence of family background, learning environments and other factors on academic outcomes.

## Limitations

- The analysis focused on selected variables rather than every variable in the dataset.
- The original dataset was analysed without additional data-cleaning operations.
- The analysis was primarily descriptive and correlational; therefore, the findings do not establish causation.
- Some categories, particularly parents with no formal education, contained very few students and required cautious interpretation.
- The unequal number of students across the two schools may affect comparisons.

## Conclusion

This project provided an opportunity to apply spreadsheet-based analytical techniques to educational data. It demonstrated how statistical summaries, comparisons and correlation analysis can reveal patterns in academic performance.

One important finding was the strong positive relationship between first-period and final grades. The project also reinforced the importance of interpreting statistical findings carefully and avoiding conclusions that go beyond the available evidence.

## Project Visualisations
### Average Final Grade by School

![Average by Schools](visualisations/Average%20by%20Schools.png)

### Average Final Grade by Gender

![Average Final Grade by Gender](visualisations/Average%20Final%20Grade%20by%20Gender.png)

### Average Final Grade by Absence

![Average Final Grades By Absence](visualisations/Average%20Final%20Grades%20By%20Absence%20.png)

### Relationship Between First Period and Final Grade

![Relationship Between First Period and the Final Grade](visualisations/Relationship%20Between%20First%20Period%20and%20the%20Final%20Grade.png)

## Dataset Source

Cortez, P. (2008). *Student Performance* *[Dataset].* UCI Machine Learning Repository.

https://doi.org/10.24432/C5TG7T

## Author

**Emmanuel Oyindenyefa Dekede**

Data Analysis Portfolio Project | 2026

**Author:** Emmanuel Oyindenyefa Dekede

