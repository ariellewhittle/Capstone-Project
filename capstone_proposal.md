# U.S. Maternal Mortality Disparities Among Women of Color, 2018–2024

**Team:** Arielle Whittle and Asaya Weston

## Purpose and impact

This capstone will build an interactive dashboard to show how maternal mortality rates changed for non-Hispanic Black, Hispanic, and non-Hispanic Asian women in the United States from 2018 to 2024. It will use the non-Hispanic White rate as a comparison and display the national rate for context. Students, community health advocates, and public health educators can use the dashboard to identify persistent gaps, communicate their size, and choose questions for follow-up research.

## Dataset and analysis

The project will use the CDC National Center for Health Statistics report *Maternal Mortality Rates in the United States, 2024*. The first release will include 35 national observations covering seven years, four published race and Hispanic-origin groups, and the U.S. total. Each record contains the year, group, live births, maternal deaths, and published deaths per 100,000 live births. In 2024, the published rate was 44.8 for non-Hispanic Black women and 14.2 for non-Hispanic White women. The dashboard will show whether gaps of this size persist across the study period and how they vary by comparison group.

## Technical design and data management

Google Cloud Storage will retain a dated copy of the CDC source and the prepared CSV. A Python and Pandas ingestion script will validate required fields, confirm unique year and group combinations, and check that published rates agree with the counts within rounding precision. SQLite will store validated observations and source metadata. FastAPI will serve read-only JSON to Streamlit through GET /rates for filtered observations, GET /comparisons for yearly ratios, and GET /metadata for definitions and provenance. GitHub Actions will run ingestion and API tests and a dashboard smoke test on pull requests.

## Dashboard design

Streamlit will provide three interactive views. A line chart will show annual trends for selected groups. A bar chart will compare published rates in a selected year. A third chart will show each selected group's rate divided by the non-Hispanic White rate for that same year, with a reference line at 1.0. Chart labels will identify the rate units, comparison group, and source. Users will be able to download the filtered observations as a CSV.

## Ethics and limitations

The source contains aggregated counts and rates, so the project will store public group-level data only. The dashboard will use the CDC's group labels and explain that the national total includes groups the table does not report separately. If future versions add age breakdowns, suppressed estimates will stay blank and be labeled. The analysis will describe differences and acknowledge possible reporting variation without attributing causes or treating broad demographic categories as uniform.

## Team roles and success measures

In the proposed split, Arielle will code ingestion, SQLite, and FastAPI and write backend tests. Asaya will code Streamlit, visualizations, and GitHub Actions and write the dashboard smoke test. Both will design the architecture and agree on the API contract. Success requires loading all 35 records, passing API tests for filtering and rate ratios, and delivering three interactive charts with working controls.

[CDC source table](https://www.cdc.gov/nchs/data/hestat/hestat113.htm)
