## Create a Safety Results Over Time chartusing R. Information about this widget and details of its build can be found on the Rho Safety Results Over Time [Github page](https://github.com/RhoInc/safety-results-over-time).

### Data Specifications

Function accepts a data frame containing the labs and vital signs events data.  Required columns include: 

- `USUBJID` (unique subject ID)
- `VISITN` (timing of collection)
- `TEST` (name of measure)
- `STRESN` (value of measure)
- `STRESU` (unit of measure)
- `SEX`/`RACE` (subpopulation(s) of interest)

Optional columns include `STRNLO` (lower limit of normal values) and `STRNHI` (upper limit of normal values).

### To render the Safety Results Over Time chart:

```
library(safetyexploreR)
safetyResultsOverTime(data=data)
```

### Note that the Safety Results Over Time chart can be used within Shiny applications using the available output and render functions.