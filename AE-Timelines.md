## Create an Adverse Event Timeline using R. Information about this widget and details of its build can be found on the Rho AE Timelines [Github page](https://github.com/RhoInc/ae-timelines).

### Data Specifications

Function accepts a data frame containing the adverse events data.  Required columns include: 

- `USUBJID` (unique subject ID)
- `AESEQ` (unique sequence ID for each AE)
- `AEBODSYS` (higher-level term)
- `AETERM` (lower-level term)
- `ASTDY` (Study day of adverse event start (integer)
- `AENDY` (Study day of adverse event end (integer)
- `AESEV` (adverse event severity)
- `AEREL` (adverse event relatedness to treatment)

### To render the AE Timeline:

```
library(safetyexploreR)
aeTimelines(data=data)
```

### Note that the AE Timeline can be used within Shiny applications using the available output and render functions.