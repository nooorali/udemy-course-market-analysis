# Udemy Course Market Analysis

### End-to-End Data Analysis Using Microsoft Excel

## 1. Project Overview

This project presents an end-to-end analysis of historical Udemy course catalogue data using Microsoft Excel.

The analysis explores course popularity and review engagement across different subjects, learning levels, course durations, publication years, and payment types.

The primary objective is to translate raw data into meaningful insights and evidence-based business recommendations that could support training providers and course creators in evaluating course development opportunities.

The project covers the complete analytical workflow, from data profiling and cleaning to exploratory data analysis, business analysis, interactive dashboard development, and business recommendations.

This is an independent educational analysis and is not an official Udemy report.

## 2. Dashboard Preview

![Udemy Course Market Analysis Dashboard](images/01_dashboard_overview.png)

The interactive Excel dashboard provides a consolidated view of key performance indicators and allows users to explore course performance across multiple dimensions.

## 3. Business Objectives

The analysis was designed to answer the following business questions:

- Which course subjects attract the highest average number of subscribers?
- Which learning levels demonstrate greater historical course popularity?
- What is the relationship between course duration and subscriber counts?
- How do cumulative subscriber counts vary across publication years?
- How does course popularity differ between free and paid courses?
- Which payment type demonstrates a higher review rate?
- Which subjects and learning levels could be considered when evaluating paid course development opportunities?

## 4. Dataset Overview

The dataset contains historical course catalogue information covering four subject categories on Udemy.

| Attribute | Description |
|---|---|
| Original records | 3,678 |
| Cleaned records | 3,671 |
| Original columns | 12 |
| Final columns | 15 |
| Publication period | July 2011 – July 2017 |
| Subject categories | 4 |
| Learning levels | 4 |
| Payment types | Free and Paid |
| Granularity | One record per course |
| Data source | Route IT Training Center – Data Analysis Diploma |

### Source Dataset

[Download the Original Dataset](data/udemy_courses.csv)
### Main Dataset Attributes

- Course ID and title
- Course URL
- Subject
- Learning level
- Payment type
- Listed price
- Number of subscribers
- Number of reviews
- Number of lectures
- Content duration
- Publication timestamp

### Derived Columns

Three additional columns were created to support the analysis:

| Column | Purpose |
|---|---|
| `published_date` | Extract the publication date from the original timestamp |
| `publish_year` | Enable comparisons across publication years |
| `duration_group` | Categorise courses into data-driven duration groups |

## 5. Tools & Skills

**Primary Tool:** Microsoft Excel

### Data Preparation

- Data profiling and quality assessment
- Data cleaning and transformation
- Duplicate identification and removal
- Data type validation
- Text encoding correction
- Data consistency checks
- Feature engineering
- Data dictionary development

### Data Analysis

- Descriptive statistics
- Mean and median comparisons
- Distribution analysis
- Quartile analysis
- Pearson correlation analysis
- Data segmentation
- Sensitivity analysis
- KPI development
- Business-oriented analysis

### Excel Techniques

- Excel Tables and Structured References
- Conditional aggregation functions
- MEDIAN and conditional calculations
- QUARTILE.INC
- CORREL
- XLOOKUP
- IF and nested IF functions
- YEAR
- Text to Columns
- Conditional Formatting
- PivotTables
- PivotCharts
- Slicers
- Dynamic KPI cards

### Business & Communication Skills

- Business problem framing
- Analytical question development
- KPI definition
- Evidence-based decision-making
- Data storytelling
- Insight communication
- Business recommendation development
- Identification of analytical limitations

## 6. Analysis Methodology

### 6.1 Data Understanding and Profiling

The initial dataset was examined to understand its structure, granularity, variable types, value ranges, and potential data quality issues.

The profiling process included:

- Missing value assessment
- Duplicate detection
- Numeric value range validation
- Categorical consistency checks
- Logical consistency checks
- Identification of unusual records

![Data Quality Profiling](images/03_data_profiling_validation.png)

### 6.2 Data Cleaning and Transformation

The following actions were performed:

- Removed six exact duplicate records.
- Excluded one course with no recorded lectures or content duration.
- Conducted sensitivity analysis to evaluate the impact of the excluded record.
- Corrected course title encoding issues introduced during data import.
- Standardised payment type labels from TRUE/FALSE to Paid/Free.
- Extracted publication dates and years.
- Created duration groups using the distribution of course duration.
- Preserved the original source dataset separately.

Significant data cleaning decisions, their rationale, and their analytical impact were documented in a dedicated Decision Log worksheet within the Excel workbook.

The final dataset contained 3,671 unique course records and 15 columns.

### 6.3 Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand data distributions, identify patterns, evaluate relationships, and investigate differences between course segments.

The analysis included:

- Subscriber count distribution
- Mean and median comparisons
- Subject-level analysis
- Learning-level analysis
- Free versus paid course comparisons
- Course duration analysis
- Publication year comparisons
- Review engagement analysis
- Correlation between course duration and subscriber counts

![Exploratory Data Analysis](images/04_eda_overview_distribution.png)

![Group Comparisons](images/05_eda_group_comparisons.png)

Both mean and median were considered when comparing course popularity because subscriber counts exhibit a strongly right-skewed distribution.

### 6.4 Business Analysis

Additional analysis was conducted to explore business-oriented opportunities beyond the overall dataset.

This included:

- Comparing subscriber counts across paid course subjects.
- Evaluating learning levels within paid Web Development courses.
- Identifying the five most-subscribed courses.
- Identifying the five most-reviewed courses.
- Comparing historical course reach and review engagement.

The results were interpreted alongside sample sizes, data distributions, and dataset limitations.

### 6.5 Interactive Dashboard Development

An interactive Excel dashboard was developed using PivotTables, PivotCharts, Slicers, and dynamic KPI cards.

The dashboard consolidates the main analytical findings into a single visual interface and supports interactive exploration across multiple course segments.

### 6.6 Insights and Recommendations

Analytical findings were translated into business considerations and recommendations, with a clear distinction between observed evidence, possible interpretations, and untested business hypotheses.

## 7. Key Performance Indicators (KPIs)

| KPI | Result | Definition |
|---|---:|---|
| Total Courses | 3,671 | Number of unique course records |
| Total Subscriptions | 11,715,835 | Sum of recorded subscriber counts |
| Average Subscribers per Course | 3,191 | Total subscriptions divided by total courses |
| Total Reviews | 574,196 | Sum of recorded review counts |
| Review Rate | 4.90% | Total reviews divided by total subscriptions |

Review Rate is calculated using aggregated totals rather than averaging individual course review rates.

Total Subscriptions represents cumulative course-level subscriber counts and does not represent the number of unique learners.

## 8. Key Insights

### 1. Subscriber counts are strongly right-skewed

The average number of subscribers per course was 3,191, approximately 3.5 times the median of 912.

The most-subscribed course recorded 268,923 subscribers.

This demonstrates why the mean alone may overstate the popularity of a typical course and why both mean and median should be considered.

### 2. Web Development demonstrated the highest historical course popularity

| Subject | Average Subscribers | Median Subscribers |
|---|---:|---:|
| Web Development | 6,620 | 2,412 |
| Graphic Design | 1,766 | 385.5 |
| Business Finance | 1,570 | 490 |
| Musical Instruments | 1,245 | 138 |

Web Development recorded approximately 4.2 times the average subscribers per course of Business Finance, despite having a similar number of courses.

It also recorded the highest average subscriber count within the paid-course segment, at approximately 5,211 subscribers per course.

### 3. Accessible learning levels attracted more subscribers per course

All Levels and Beginner Level courses recorded the highest average subscriber counts and represented approximately 86.95% of the dataset.

The same two learning levels also recorded the highest average subscriber counts within paid Web Development courses.

However, Expert Level results should be interpreted cautiously because the category contains only 58 courses.

### 4. Free courses demonstrated greater historical reach

Free courses averaged 11,534 subscribers per course, compared with 2,422 for paid courses — approximately 4.76 times as high.

Although free courses represented only 8.44% of the dataset, they accounted for approximately 30.5% of recorded subscriptions.

This is an observed historical association and does not establish that free pricing caused higher subscriber counts.

### 5. Paid courses recorded a higher review rate

| Payment Type | Review Rate |
|---|---:|
| Paid | 5.43% |
| Free | 3.69% |
| Overall | 4.90% |

While free courses demonstrated greater historical reach per course, paid courses recorded a higher proportion of reviews relative to subscriptions.

Review Rate is an indicator of review engagement, not course quality or learner satisfaction.

### 6. Course duration showed a weak relationship with subscriber counts

Average subscriber counts increased across duration groups, from approximately 1,933 for Very Short courses to 5,087 for Long courses.

However, the Pearson correlation coefficient between course duration and subscriber counts was approximately +0.162, indicating a weak positive linear relationship.

Course duration alone is therefore insufficient to explain differences in course popularity.

### 7. Older courses recorded higher cumulative subscriber averages

Courses published in earlier years generally recorded higher average subscriber counts.

Older courses may have had more time to accumulate subscribers, and 2017 represents only a partial publication year.

This pattern should not be interpreted as evidence of declining market demand over time.

![Key Insights](images/06_key_insights.png)

## 9. Business Recommendations

### Evaluate Web Development Opportunities

Consider Web Development as a candidate subject for future course development, supported by its strong historical subscriber performance across both the overall dataset and the paid-course segment.

Validate current demand, competition, and organisational capabilities before making investment decisions.

### Consider Accessible Learning Levels

Consider All Levels and Beginner Level courses when the business objective is broad audience reach.

The final learning level should remain aligned with the intended audience and educational objectives.

### Explore a Free-to-Paid Strategy

Evaluate whether free introductory courses could help build an audience for paid educational content.

This should be tested through a controlled pilot, as the available dataset does not contain conversion or revenue information.

### Prioritise Learning Objectives Over Course Duration

Determine course duration based on content requirements and learning objectives rather than assuming that longer courses will necessarily attract more subscribers.

### Validate Current Market Conditions

Collect updated market, competitor, pricing, enrolment, and cost information before committing resources to course development.

Historical course popularity should be treated as an input to further investigation rather than a definitive indicator of current commercial opportunities.

![Business Recommendations](images/07_business_recommendations.png)

## 10. Interactive Dashboard Features

The dashboard includes:

- Five dynamic KPI cards.
- Six analytical charts.
- Three interactive slicers.
- Dynamic filtering across connected visualisations.
- Automatic recalculation of KPIs based on selected filters.

### Available Filters

- Subject
- Learning Level
- Payment Type

### Filtered Dashboard Example

The following example demonstrates the dashboard filtered to Business Finance and Paid courses.

![Filtered Dashboard](images/02_dashboard_filtered_business-finance_paid.png)

### Dashboard Demonstration

[Watch the Interactive Dashboard Demo](demo/dashboard_demo.mp4)

The demonstration shows how slicers dynamically update the dashboard's KPIs and visualisations.

### Excel Workbook

[Download the Complete Excel Workbook](Udemy_Course_Analysis.xlsx)

The workbook includes the cleaned dataset, data dictionary, data profiling, decision log, exploratory data analysis, business analysis, interactive dashboard, insights, and business recommendations.

For the full interactive experience, download the workbook and open it in Microsoft Excel Desktop.

## 11. Limitations

The following limitations should be considered when interpreting the results:

- The dataset covers historical course publication dates from 2011 to July 2017 and does not represent current market conditions.
- Subscriber counts are cumulative and do not identify unique learners.
- Subscription dates are unavailable, preventing direct analysis of annual enrolment trends.
- Older courses may have had more time to accumulate subscribers.
- The dataset does not contain revenue, costs, profitability, or conversion information.
- Listed prices may not reflect actual transaction prices, and the currency is not confirmed.
- Course duration is interpreted as hours based on observed values rather than verified source documentation.
- Review counts do not provide course ratings or direct measures of learner satisfaction.
- Small sample sizes may reduce the reliability of certain group comparisons.
- Observed relationships do not establish causation.

## 12. Repository Structure

## 12. Repository Structure

```text
udemy-course-market-analysis/
│
├── README.md
├── Udemy_Course_Analysis.xlsx
│
├── data/
│   └── udemy_courses.csv
│
├── images/
│   ├── 01_dashboard_overview.png
│   ├── 02_dashboard_filtered_business-finance_paid.png
│   ├── 03_data_profiling_validation.png
│   ├── 04_eda_overview_distribution.png
│   ├── 05_eda_group_comparisons.png
│   ├── 06_key_insights.png
│   └── 07_business_recommendations.png
│
└── demo/
    └── dashboard_demo.mp4
```

## 13. Project Conclusion

This project demonstrates how historical course catalogue data can be transformed into structured analytical findings, interactive visualisations, and practical business considerations using Microsoft Excel.

Beyond dashboard development, the project emphasises data quality, statistical interpretation, analytical reasoning, business understanding, and responsible communication of findings.

The results highlight the importance of combining technical analysis with business context and recognising the limitations of available evidence before making recommendations.

## 14. Acknowledgements & Data Source

The dataset was provided as part of the Data Analysis Diploma at Route IT Training Center.

The analysis, dashboard, and business recommendations were developed as an independent portfolio project.

The original dataset provenance and redistribution licence have not been independently verified.

## Author

**Noor Ali Helmy**

[LinkedIn](https://www.linkedin.com/in/noor-ali-helmy/)
