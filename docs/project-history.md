# Movie Explorer: design notes

Prepared by Katherine Yi. Portfolio documentation updated October 2026 from the March 2023 course project.

## Goal
Compare movie budgets and box-office revenue through five coordinated views.

## Data preparation
Extract release years, parse dates, fill missing MPAA ratings with Unrated, and rename revenue columns. The prepared CSV contains 3,401 movies released between 1936 and 2019.

## Visual design
Two repeated scatterplots compare worldwide and domestic gross against log-scaled budgets. A release-date tick strip adds time selection. Ranked horizontal bars show distributor and MPAA counts. Genre colors connect the point and timeline views. Tooltips expose movie details.

## Updated implementation
The final specification uses Vega-Lite v5 parameter predicates. Mean lines and labels share filtered aggregation. Timeline brushing is horizontal. The local browser host loads the bundled CSV.

## Interpretation
Revenue is gross, not profit. Scatterplots exclude movies with either revenue measure at or above $1 billion. Bar and timeline populations can differ from scatterplot populations. Distributor counts describe the dataset rather than market share.

## Follow-up work
Responsive chart sizing, keyboard interaction, inflation adjustments, and wider revenue ranges.
