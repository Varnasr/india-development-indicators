# India Development Indicators

Live at **https://devindicators.impactmojo.in/**

A dashboard of India's economic, health, education, infrastructure and
environmental indicators. Thirteen series come live from the World Bank Indicators
API when the page opens. Three sets of figures are typed in by hand, because
their publishers have no open API, and each names its source and year on the page:

- National Human Development Index: UNDP, Human Development Report 2026
- State Human Development Index: Global Data Lab, version 10.2 (2023)
- Central government spending: Union Budget 2026-27, Expenditure Profile, Statement 3

## Stack

- HTML, CSS and JavaScript in one file, with no build step
- Chart.js 4.6.3 from jsDelivr, pinned and hashed
- The ImpactMojo top bar, design and fonts in `site-chrome/`, copied from the
  ImpactMojo repository

## Features

- Ten charts, each with a data table, a CSV download and a PNG download
- One CSV of every figure on the page for the years chosen
- A line that gives the date the figures were retrieved, the date the World Bank
  last updated them and the latest year of data
- A policy timeline from 2014 to 2026 with a source link for each entry
- A choice of years that is kept in the address, light and dark themes, and a
  print layout

## Development

```bash
python3 -m http.server 8000     # then open http://localhost:8000
python3 scripts/check.py        # static checks, run by CI
```

`CLAUDE.md` describes how the figures are kept up to date.
