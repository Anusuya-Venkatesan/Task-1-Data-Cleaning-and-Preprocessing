# Task 1: Data Cleaning and Preprocessing

## Dataset
Customer Personality Analysis (Kaggle), supplied as `marketing_campaign.csv`.

## Tool
Microsoft Excel-compatible `.xlsx` workbooks were created from the supplied CSV.

## Files
- `customer_personality_raw.xlsx` — original source data copied into an Excel workbook without cleaning.
- `customer_personality_cleaned.xlsx` — cleaned data, cleaning summary, and outlier review sheets.
- `README.md` — this summary.

## Cleaning performed
1. **Missing values:** Found 24 missing values in `Income`. Replaced them with the median income (51,382).
2. **Duplicates:** Found 0 exact duplicate rows and removed 0.
3. **Text standardization:** Trimmed leading/trailing spaces, collapsed repeated spaces, and standardized capitalization in text fields. Preserved common labels such as `PhD` and `YOLO`.
4. **Date format:** Parsed `Dt_Customer` as a date and formatted it as `DD-MM-YYYY` in Excel.
5. **Column names:** Converted headers to lowercase snake_case (for example, `Year_Birth` → `year_birth`).
6. **Data types:** Kept numeric fields as numeric/integer values and `dt_customer` as a date.
7. **Outliers:** Flagged 11 potential outlier/review record(s). Income was assessed using the 1.5×IQR rule (bounds: -13,588 to 117,416); birth years before 1920 were also flagged for review. Original values were preserved rather than automatically deleted or capped, because unusual values should be verified before changing.
8. **Final quality check:** Rechecked row count, missing Income values, column names, and date parsing.

## Before and after
- Source rows: 2240
- Final rows: 2240
- Source columns: 29
- Final columns: 29
- Missing Income values before cleaning: 24
- Missing Income values after cleaning: 0
- Exact duplicate rows removed: 0

## Notes
The raw workbook preserves the supplied source values. The cleaned workbook includes:
- `Cleaned Data`
- `Cleaning Summary`
- `Outlier Review`

Outlier candidates are documented for review; their original values remain unchanged to avoid silently altering potentially valid customer records.
