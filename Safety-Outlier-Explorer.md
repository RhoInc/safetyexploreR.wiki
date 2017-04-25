## Create a Safety Outlier Explorer using R. Information about this widget and details of its build can be found on the Rho Safety Histogram [Github page](https://github.com/RhoInc/safety-outlier-explorer).

### To render the Safety Outlier Explorer with default settings using the example data:

```
library(safetyexploreR)
safetyOutlierExplorer(data=ADBDS)
```

### Note that the Safety Outlier Explorer can be used within Shiny applications using the available output and render functions.