# task1_Data_cleaning_Movies_SWYNEX
# SWYNEX - Task 1: Data Cleaning & Preparation

## Dataset Overview
- **Repository Name:** `task1_Data-cleaning-Movies_SWYNEX`
- **Dataset Name:** TMDB 5000 Movies Dataset (`Cleaned_tmdb_5000_movies.xlsx`)
- **Source:** Kaggle
- **Tool Used:** Microsoft Excel (Power Query Editor)

## Key Cleaning Steps Performed
1. **Removed Duplicates:** Identified and removed duplicate records to ensure data uniqueness.
2. **Handled Missing Values:** Replaced blank/empty cells in columns such as `homepage`, `production_companies`, and `tagline` with `'Not Available'` or `'No Tagline'`.
3. **Resolved Data Errors:** Fixed formatting and type errors (`<1%`) in `budget`, `popularity`, `revenue`, and `runtime` columns by replacing error values with `0`.
4. **Standardized Date Format:** Cleaned the `release_date` column by removing invalid date errors and formatting dates uniformly.
5. **Validated Data Quality:** Verified 100% valid column profiling across the entire dataset before loading into Excel.
