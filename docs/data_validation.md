# Data Validation

Checks 1–13, 15, and 16 were run by Claude, using Python, on read-only copies of the files. No data was changed.

## Data source

Official Israel Police data from data.gov.il: three yearly files (2023, 2024, 2025), combined into `data/Israel_Crime_2023_2025.csv`. The yearly files are not included in this project because of their size (about 76–80 MB each).

The combined file has 9,758 rows and 9 columns. Each row is a group of offenses, so totals must be calculated by **summing `Record_Count`**, not by counting rows.

## Check 1: Combined file against the source files

Counts were compared for every combination of year, quarter, district code, category code, and offense type code.

- Combinations compared: 9,758
- Mismatches: **0**
- Total in both: **1,221,928**

## Check 2: Excluded records

Records marked `Data entry error` (category code -1) are excluded from the analysis but remain in the CSV.

| Year | All records | Data entry error | Used in analysis |
|---|---:|---:|---:|
| 2023 | 424,109 | 480 | 423,629 |
| 2024 | 399,213 | 578 | 398,635 |
| 2025 | 398,606 | 781 | 397,825 |
| **Total** | **1,221,928** | **1,839** | **1,220,089** |

## Check 3: File quality

- Duplicate rows: 0
- Missing values: only `District_Code`, in 565 rows labeled `Unspecified`

## Check 4: Translation

The English category and offense names were compared side by side with the Hebrew names in the source files. No errors were found. This was a review by Claude, not by a professional translator.

## Check 5: Sketch against the data

All figures in the original dashboard sketch match the combined file.

## Check 6: Data embedded in the dashboard

The data inside `index.html` is an exact, character-for-character copy of the CSV. After excluding data entry errors, the dashboard uses 9,671 rows with a total of 1,220,089 offenses, matching Check 2.

## Check 7: KPI calculations

The dashboard's KPI results were compared with a separate calculation made in Python directly from the CSV. All 300 combinations of year (2024, 2025), district, and category were tested. Mismatches: **0**.

Values shown for 2025, all districts and categories:

| Card | Value | Context |
|---|---|---|
| Recorded offenses | 397,825 | 0.2% fewer than in 2024 (398,635) |
| Largest increase | +1,794 | Fraud and exploitation, +14.5% |
| Largest decrease | -3,850 | Vehicle theft or unauthorized use, -18.0% |
| Districts with an increase | 4 of 7 | Led by Southern, +3,292 |

## Check 8: Quarterly trend chart

The 12 quarterly totals were compared with a separate calculation from the CSV for all 150 combinations of district and category. Mismatches: **0**. Labels were also checked for text cut off at the edges of the chart.

## Check 9: Police district chart

District totals, previous-year totals, and sort order were compared with a separate calculation from the CSV for both years and all categories (30 combinations). In every case the seven districts plus unspecified and nationwide records add up to the overall total. Mismatches: **0**.

A visual check found two display bugs, both fixed: the note at the bottom fell outside its panel, and very large percentages overlapped the counts.

## Check 10: Crime category chart

The categories shown, their order, their totals, and their previous-year totals were compared with a separate calculation from the CSV for all 300 combinations of year, district, and category. Mismatches: **0**.

A display check over the same combinations found that long names (such as "Offenses against life") did not fit their column. This was fixed, and the repeated check found no cut-off or overlapping text.

## Check 11: Offense table

The text shown in the table (rank, name, count, percentage change, and flags) was compared with a separate calculation from the CSV for all 300 combinations of year, district, and category. Mismatches: **0**.

Two long names are shortened with "..." on a small laptop screen: "Kidnapping, coercion and false imprisonment" and "Trading or possessing stolen vehicle parts". The full name appears when pointing at the row.

## Check 12: Filters, clicks, and drill-down

Tested in an automated browser with real selections, clicks, and key presses:

- All 240 filter combinations (2 years, 7 districts plus "All", 14 categories plus "All"): the total matched the CSV and the table title matched the category. Mismatches: **0**.
- Clicking each of the seven districts and the five leading categories, clicking again to clear, the "Back" link, and Reset all worked as planned.
- The charts can also be used with the keyboard (Tab, Enter, Space).

Long offense names wrapped onto a second line in the KPI cards under some filters. This was fixed.

Checks 6–12 were repeated after the design changes in Step 9, with no mismatches.

## Check 13: Final check of the text on the screen

The text shown in the finished dashboard was read from the page and compared with a separate calculation from the CSV, for all 240 filter combinations. This covered the four cards, all 12 quarters, the district and category charts, the insight lines, and the flags. The offense table was checked the same way for 300 combinations. Mismatches: **0**.

**Screen sizes.** No horizontal or vertical scrolling is needed in browser windows from 1000 x 560 up to 2560 x 1300. In narrow windows, some long names and titles are shortened with "..." and shown in full when pointing at them. On a phone, the panels are stacked and the page scrolls; the dashboard is designed for computer screens.

**Browser.** These checks were run in Chromium, the engine behind Chrome and Edge. Firefox and Safari were not available for testing.

## Check 14: Manual checks by the student

These checks were done by the student herself, without AI:

- **Excel:** she filtered the CSV to 2025, removed `Data entry error`, and summed `Record_Count`. Result: **397,825**, the same as the dashboard.
- **Dashboard in Chrome, on her own computer:** she tested a filter and a click on a chart. Everything worked and no scrolling was needed.

## Check 15: Quarter filter

After the quarter filter was added, the text on the screen was compared again with a separate calculation from the CSV, for all 1,200 combinations of year, quarter (including full year), district, and category. The offense table was checked for 1,500 combinations. Mismatches: **0**.

A visual check found that the category chart could stay too short after pressing Reset. This was fixed, and chart height was added to the automated checks.

## Check 16: Published dashboard

The dashboard on GitHub Pages was opened in a separate browser that was not signed in to the student's account. The 2025 total (397,825), filtering by the Northern district (49,135), Reset, and the single-screen view all worked. This check was made before the quarter filter was added.

## Known limitations

- **Offenses, not cases.** The source files contain an identifier that repeats across rows and appears to represent a case. It is not in the combined file, so the dashboard reports recorded offenses only.
- **Records without a regular district.** After filtering, 9,210 records are `Unspecified` and 107 are `Nationwide`. They are included in totals but do not belong to any of the seven districts.
- **Unusual quarter.** In Q4 2023, 5,069 records have no district, compared with 126–588 in every other quarter. The data does not explain why.
- **Repeated name.** `Other offenses` is both a category (code 1200) and an offense type within Economic (code 903). Calculations must use codes, not names alone.
- **No population data.** Counts must not be read as crime rates or as a measure of danger.
