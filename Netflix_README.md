# Netflix Movies & TV Shows — Exploratory Data Analysis

## Project Overview

This project explores the Netflix titles catalogue to examine its content mix and descriptive patterns across content type, genres, countries, directors, ratings and dates. The analysis uses Python and pandas for data exploration and cleaning, and Matplotlib and Seaborn for visualization.

## Business Objective

Explore the composition and characteristics of Netflix's catalogue and identify descriptive insights that may inform catalogue strategy. The analysis is descriptive: catalogue counts alone cannot establish audience demand, profitability or causal effects.

## Dataset

- **Source file:** `netflix.csv` (filename used in the Colab runtime; source dataset commonly known as the Netflix titles catalogue)
- **Original notebook records:** 8,807 rows and 12 columns
- **Unique title IDs reported in the original analysis:** 8,807 `show_id` values
- **Scope:** Movies and TV Shows

The notebook rechecks the dataset's structure and explores missing values. The original analysis identified 73 genre/category labels; genre counts are not mutually exclusive because a title can be assigned multiple categories.

## Tools and Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Analysis

1. Initial inspection of dataset shape, columns and data types
2. Movies vs. TV Shows distribution
3. Missing-value assessment
4. Exploration of countries, directors and ratings
5. Date validation for records where the catalogue-added date appears earlier than the release year
6. Genre/category analysis, including whitespace normalization and visualization
7. Separate exploration of Movies and TV Shows
8. A robust helper function to explore the most frequently credited directors within selected movie genres

## Selected Findings from the Original Analysis

The original notebook reported these top five genre/category counts:

| Genre/category | Count |
|---|---:|
| International Movies | 2,624 |
| Dramas | 1,600 |
| Comedies | 1,210 |
| Action & Adventure | 859 |
| Documentaries | 829 |

These are title–genre associations, not mutually exclusive title totals. They should be revalidated against the cleaned data after whitespace normalization.

## Data Quality Considerations

- Missing values are assessed by count and percentage.
- Date fields are parsed using pandas, with invalid parsing handled as missing.
- Date comparisons are treated as records to investigate, rather than automatically assumed to be errors.
- Genre/category strings are normalized for whitespace before counting.
- Missing country, director, rating and date values can limit analysis.

## Limitations

- The dataset describes catalogue titles, not viewership or engagement.
- Catalogue frequency is not a direct measure of popularity, profitability or content quality.
- Genre/category assignments overlap.
- Missing values may affect specific comparisons.
- Historical catalogue patterns should not be treated as forecasts without additional data and validation.

## Repository Contents

- `Netflix_GitHub.ipynb` — Exploratory analysis notebook
- `README.md` — Project overview, methods, selected findings and limitations

## Author

Jagdeep N
