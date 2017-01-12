## Create a Safety Shift Plot using R. Information about this widget and details of its build can be found on the Rho Safety Shift Plot [Github page](https://github.com/RhoInc/safety-shift-plot).

### Data Specifications

Function accepts a data frame containing the labs and vital signs events data.  Required columns include: 

- `USUBJID` (unique subject ID)
- `VISITN` (timing of collection)
- `TEST` (name of measure)
- `STRESN` (value of measure)

### To render the Safety Shift Plot:

```
library(safetyexploreR)
safetyShiftPlot(data=data)
```

### Note that the Safety Shift Plot chart can be used within Shiny applications using the available output and render functions.