# Netflix-data-cleaning-excel
Data cleaning and preprocessing of the Netflix Movies &amp; TV Shows dataset using Microsoft Excel.
### Netflix Movies & TV Shows — Data Cleaning Summary (Excel)

1. **Duplicate Check:** Ran Excel's **Remove Duplicates** across `show_id` and key fields; confirmed zero duplicate records.
2. **Missing Value Handling:** Identified blanks in `director`, `cast`, and `country` using **Go To Special -> Blanks** and standardized them with `unknown`, and checked `rating` / `date_added` via filters.
3. **Date Standardization:** Converted `date_added` from text with leading spaces into valid Excel Date values using **Text to Columns (MDY)** and formatted consistently as `dd-mm-yyyy`.
4. **Duration Splitting & Text Standardization:** Split `duration` into numeric `duration_value` and `duration_unit`, then standardized `Seasons` to `Season` via **Find & Replace** so TV show durations group uniformly.
5. **Schema & Data Types:** Verified uniform lowercase column headers (`show_id`, `date_added`, `release_year`, `duration_value`, `duration_unit`) and confirmed integer/date types across numeric and date columns before saving as `.xlsx`.
