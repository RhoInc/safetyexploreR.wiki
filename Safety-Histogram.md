## Create a Safety Histogram using R. Information about this widget and details of its build can be found on the Rho Safety Histogram [Github page](https://github.com/RhoInc/safety-histogram).

### Data Specifications

Function accepts a data frame containing the labs and vital signs events data.  Required columns include: 

- `USUBJID` (unique subject ID)
- `VISITN` (timing of collection)
- `TEST` (name of measure)
- `STRESN` (value of measure)
- `STRESU` (unit of measure)

### To render the Safety Histogram:

```
library(safetyexploreR)
safetyHistogram(data=data)
```

### Note that the Safety Histogram can be used within Shiny applications using the available output and render functions.