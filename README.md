# Crime Trends in Israel | 2023–2025

> **Status:** in progress. All eight data elements, the filters, and the drill-down work. Publishing remains.

An interactive, single-screen dashboard about recorded offenses in Israel, created as an individual assignment in the BI and Data Visualization course.

**Audience:** district commanders, crime analysts, and senior decision-makers in the Israel Police.

This is a student project. It is not an official Israel Police product.

## Files

| File | Content |
|---|---|
| `index.html` | The dashboard, with the data embedded |
| `data/Israel_Crime_2023_2025.csv` | The dataset |
| `docs/Dashboard_Sketch.pdf` | The original sketch |
| `docs/decisions.md` | Design decisions and rationale |
| `docs/data_validation.md` | Accuracy checks and data limitations |
| `docs/prompts.md` | Use of AI and main prompts |

## About the data

Source: Israel Police, data.gov.il. The three yearly files were combined, translated into English, and grouped by year, quarter, district, and offense type.

- Numbers represent recorded offenses, not investigation cases.
- Records marked `Data entry error` are excluded from the analysis.
- The data has no population figures, so counts do not show which district is more dangerous.
