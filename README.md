# Is Ithaca Losing Its Winters?

A scrollytelling data story that uses 130 years of daily records from Cornell's weather station to test a claim every Cornellian has heard: *"It doesn't snow like it used to."*

**[View the live story](https://williambiloski-ithacawinters.share.connect.posit.cloud)**, or open `index.html` in a browser.

![The live story showing the total winter snowfall chart, with narrative text in the left sidebar](images/screenshot.png)

## Overview

The story moves through seven charts. It looks at total snowfall, monthly snowfall by decade, the length of the snow season, days with snow on the ground, and how winter temperature relates to snowfall. Key findings:

- Ithaca averages **62 inches** of snow a winter. The last ten winters averaged only **52 inches**, the lowest ten-year average since 1938.
- Since 2001 the first snow arrives about **8 days later** (around November 15), and the snow season has shrunk to **146 days**.
- December and January lost the most snow. Days with snow on the ground fell by almost **10** compared with 1951–2000.
- Each **1°F** of warmer winter (Dec–Feb) goes with about **3 inches** less snow.

The answer depends on what you compare against. Today's winters look like those of the early 1900s, but they are clearly milder and less snowy than those of the late 20th century.

## Data

Daily observations from the NOAA station **ITHACA CORNELL UNIVERSITY, NY US (USC00304174)**, 1893–2026 (`data/data.csv`). A "winter" runs from July to June. Winters missing more than 10% of their October–May snowfall readings are excluded.

## Built with

[Quarto](https://quarto.org) with the [closeread](https://closeread.dev) scrollytelling extension, and R (tidyverse / ggplot2). `renv.lock` pins the package versions.

To rebuild `index.html`:

```bash
quarto render index.qmd
```
