# Design Decisions

For each decision, Claude presented options with advantages and disadvantages, and the student chose one. The rationale texts were drafted by Claude.

## Dashboard objective

This dashboard helps district commanders, crime analysts, and senior decision-makers in the Israel Police see how recorded offenses changed between 2023 and 2025. It supports decisions about which offense types and districts need closer review, and where to investigate the causes of unusual changes.

## Step 2: Fitting the sketch to the requirements

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 1 | Trend chart | One continuous 12-quarter line, 2023–2025, instead of a separate line per year | The goal is to show how recorded crime changed over the whole period |
| 2 | KPI cards | Total, largest increase, largest decrease, and number of districts with an increase | The total barely changed in 2025, while individual offense types moved sharply in opposite directions. Changes are ranked by count, because percentages mislead for rare offenses |
| 3 | Exceptions | Top-10 offense table that flags changes of 10% or more, using one accent color plus an arrow | Shows both what is common and what is unusual. The 10% threshold is a design choice, not an official standard |
| 4 | Year filter | 2024 and 2025 can be selected; 2023 is the baseline and stays visible in the trend line | Every selectable view has a prior year to compare with |
| 5 | Drill-down | Clicking a category updates the offense table in place, with a changing title and a "Back" link | Summary and detail stay visible side by side; the click behaves like the category filter |
| 6a | Chart titles | A descriptive title plus an insight line calculated from the filtered data | Insights stay correct under any filter |
| 6b | Axes | The trend axis is shortened and labeled as such; bar charts always start at zero | The trend is readable and the scale is disclosed |

**Number of elements:** 8 data elements (4 KPI cards, 3 charts, 1 table) plus 3 interactive filters (a fourth was added in Step 12). Each KPI card shows a distinct metric, and more elements would create visual clutter.

**Planned filter behavior:** the district and category filters update the whole screen. The selected year is highlighted in the trend chart, and the selected district is highlighted in the district chart while the others stay visible for comparison. A Reset button is included as a recommendation; it is not a lecturer requirement.

## Step 3: Technical plan

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 7 | Publishing | GitHub Pages | A public link that does not depend on Claude; keeps the dashboard, data, and prompts together |
| 8 | Data loading | Data embedded in `index.html`, with the CSV submitted alongside | Opens with a double click and has fewer points of failure. The embedded data will be compared with the CSV |
| 9 | Charts | Drawn directly in SVG, without a library | Three simple charts do not need a library; full control over highlights, labels, and fit |
| 10 | Files | Organized structure with `data` and `docs` folders | Evidence for the submission and reflection is collected during the work |

## Step 5: Layout

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 11 | Panel layout | The offense table is a full-height column on the right; the trend chart is the widest panel, with the district and category charts below it | In the sketch's 2x2 layout, ten table rows overlapped on a small laptop screen |

Measured table row height (at least 19 px is needed for one line of text):

| Browser window | Sketch layout (2x2) | Chosen layout |
|---|---:|---:|
| 1366 x 650 | 12 px | 34 px |
| 1440 x 780 | 19 px | 47 px |
| 1920 x 950 | 27 px | 64 px |

Neither layout required scrolling at these sizes. The student also opened the layout on her own computer and saw no scrolling.

## Steps 6–7: KPI cards and charts

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 12 | District card | Show only the district with the largest increase, not all names | Four names wrapped onto a second line and took height from the charts |
| 13 | District insight line | Show the district with the largest decrease | Complements the card, which shows the largest increase. Highlighting where offenses are concentrated could suggest that some districts are more dangerous |
| 14 | Selected category outside the top five | It takes the fifth place, highlighted, and the title changes (for example, "Top four categories and Traffic") | The user always sees the selection and how it compares with the largest categories |
| 15 | Offense table insight line | State how many of the listed types changed by 10% or more | Explains the orange flags and avoids repeating the message of the category chart |

## Step 8: Interactivity

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 16 | Clicking a district bar | Filters by that district, like clicking a category | Both bar charts behave the same way, so the user does not have to guess where clicking works |

Clicking a selected bar again clears it. The "Districts with an increase" card and the district chart always compare all seven districts, even when one is selected.

## Step 9: Design

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 17 | Main indicator | The "Recorded offenses" card has a dark background with white text | Not all elements should have equal visual weight; this uses a color already in the palette |
| 18 | Offense names in the cards | Dark and semi-bold instead of gray | Follows the usability finding below |
| 19 | Table title | "Most common offense types" instead of "Top offense types" | States that the table is ranked by count, not by change. The link beside it was shortened from "Back to all" to "Back" so the longest title fits on one line |

**Usability finding.** The student was asked which Property offense in the Northern district increased most in 2025. She answered "Malicious property damage", which is the most common offense and the one with the largest decrease. The correct answer was "Extortion" (+184). Decisions 18 and 19 were proposed by Claude and approved by the student to make the difference between "most common" and "changed most" clearer.

**Design check.** Palette: navy, blue, orange (exceptions only), and gray-blue neutrals. All text has a contrast ratio of at least 4.8:1, and the smallest text is 12 px (11 px in narrow windows). The gray trend line was darkened, and the main card now also flags changes of 10% or more, like the rest of the dashboard.

## Step 10: Final checks

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 20 | Flags on small numbers | A change of 10% or more is flagged only if the previous year had at least 100 offenses | A rise from 3 to 9 offenses is +200% but not a meaningful exception. The percentage is still shown. The value 100 is a design choice, disclosed in the footer |

The table's insight line was reworded to match, for example "2 of 10 flagged for a change of 10% or more".

## Step 11: Publishing

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 21 | Who uploads the files | The student, through the GitHub website | She wanted hands-on experience and to be able to explain the process |

## Step 12: Requirements review

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 22 | Quarter filter (requested by the student) | A fourth filter: Full year (default), Q1, Q2, Q3, or Q4. A quarter is compared with the same quarter of the previous year | Users can look at a whole year or at one quarter. Comparing the same quarter avoids misleading seasonal differences |

When a quarter is selected, the trend chart still shows all 12 quarters and highlights that quarter in each year.

**Main card wording.** The context line was changed from "-0.2% vs. 398,635 in 2024" to "0.2% fewer than in 2024 (398,635)", so the direction is clear at a glance. The dashboard does not label changes as "good" or "bad": the data has no targets, and fewer recorded offenses does not necessarily mean less crime.

**Narrow and low windows.** The longer card text caused sideways scrolling in windows about 1,040 px wide. The layout was adjusted for narrow and low windows; the design on regular laptop and desktop screens did not change.

## Challenges

- **No targets in the data.** The guidelines ask that users see whether values are good or poor. No target was invented; values are compared with the previous year.
- **Fewer recorded offenses does not necessarily mean less crime.** Reporting and recording may also change.
- **No population data.** District counts cannot show which district is more dangerous, so the "Highest district count" card was replaced.
- **Many categories, few colors.** There are 14 categories after filtering, but only 3–4 colors are recommended.
- **Ten table rows on one screen.** Expanding the table from five to ten rows did not fit the sketch layout, so the layout was changed.
- **2023 has no prior year,** so it cannot be shown with the same context as 2024 and 2025.

## Changes from the original sketch

| Original sketch | Revised plan |
|---|---|
| Trend chart with 2024 and 2025 only | Continuous line covering 2023–2025 |
| Cards for year-over-year change, leading category, and highest district | Cards for largest increase, largest decrease, and districts with an increase |
| Top five offense types | Top ten, with flagged exceptions |
| Descriptive titles | Descriptive titles plus calculated insight lines |
| Four equal panels (2x2) | Wide trend chart and a full-height table column |
