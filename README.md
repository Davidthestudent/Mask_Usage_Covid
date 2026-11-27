# Mask usage vs COVID-19 cases in US states

Exploratory analysis of the relationship between how often people reported wearing masks and the number of COVID-19 cases, by US state, during the 2020 lockdown period.

Notebook: `Covid_mask_usage.ipynb` (pandas, seaborn, matplotlib).

## What the notebook does

1. Loads the county-level mask-usage survey (shares of "never", "rarely", "sometimes", "frequently", "always") and case counts, aggregates to state level.
2. Computes Pearson correlations between each usage frequency and case numbers and shows them as a bar chart and a heatmap.
3. Ends with a deliberately misleading ("black hat") visualisation of the same data to show how axis choices change the story.

## Result

Reported frequent mask usage correlates negatively with case counts at state level; "never" and "rarely" correlate positively. Correlation only, no causal claim: states differ in density, testing and timing.
