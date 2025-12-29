# CBLS Wetlab Analysis Scripts

General analysis scripts for CBLS wetlab daily measurements and monitoring.

## Scripts

### daily-measurements.Rmd

- **Author:** Lauren Zane
- **Purpose:** Visualize daily water quality measurements from CBLS aquarium tanks
- **Input:** `../Data/Daily_measurements_tracking.csv`
- **Output:** Time series plots for temperature, salinity, pH, and light values

**Dependencies:**
- dplyr
- tidyverse
- ggplot2
- lubridate
- RColorBrewer

**Usage:**
1. Update working directory path in the script
2. Ensure `Daily_measurements_tracking.csv` is in the `../Data/` directory
3. Knit in RStudio to generate visualizations

## Related Data

- [Daily measurements data](../Data/)
- [Output figures](../Output/)

## Related Resources

- [CBLS Wetlab Protocols](../CBLS_Wetlab_Protocols/)
- [Project-specific analyses](../CBLS_Projects/)
