## Create an Adverse Event Timeline using R. Information about this widget and details of its build can be found on the Rho AE Timelines [Github page](https://github.com/RhoInc/ae-timelines).

### To render the AE Timeline with default settings using the example data:

```
library(safetyexploreR)
aeTimelines(data=ADAE)
```

### Note that the AE Timeline can be used within Shiny applications using the available output and render functions.