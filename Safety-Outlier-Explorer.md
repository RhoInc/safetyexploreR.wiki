## Create a Safety Outlier Explorer using R. Information about this widget and details of its build can be found on the Rho Safety Histogram [Github page](https://github.com/RhoInc/safety-outlier-explorer).

### Data Specifications

Function accepts a data frame containing the labs and vital signs events data.  Required columns include: 

- `USUBJID` (unique subject ID)
- `VISITN`/`VISIT`/`DY` (timing of collection)
- `TEST` (name of measure)
- `STRESN` (value of measure)
- `STRESU` (unit of measure)

Optional columns include `STRNLO` (lower limit of normal values) and `STRNHI` (upper limit of normal values).

### To render the Safety Outlier Explorer:

```
library(safetyexploreR)
safetyOutlierExplorer(data=data)
```

### Note that the Safety Outlier Explorer can be used within Shiny applications using the available output and render functions.