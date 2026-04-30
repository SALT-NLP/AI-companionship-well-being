# Interaction with AI Companions and Psychological Well-being

This repository provides materials to reproduce the main findings reported in the manuscript. It includes:

- De-identified survey data
- Statistical analysis code
- A browser extension used for chat history data donation

## Repository Structure

```text
.
├── data.csv
├── AI_companionship_analysis_r_code.Rmd
└── data_donation_extension/
```

## Files

### `data.csv`

This file contains the de-identified dataset used for the primary analyses reported in the paper.

All personally identifiable information has been removed or anonymized. Variables correspond to survey measures described in the manuscript and supplementary materials.

### `AI_companionship_analysis_r_code.Rmd`

This R Markdown file contains the analysis code used in the study.

All statistical analyses were conducted in R version 4.5.0. We employed linear regression models for the primary analyses and used Heckman selection models to correct for potential selection bias in subsample analyses involving chat history data.

### `data_donation_extension/`

This folder contains the source code for the browser extension developed for this study. The extension was designed to help participants export their chat history from the Character.AI platform and voluntarily donate it to the research team.
