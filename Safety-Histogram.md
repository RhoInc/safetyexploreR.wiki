## Create a Safety Histogram using R. Information about this widget and details of its build can be found on the Rho Safety Histogram [Github page](https://github.com/RhoInc/safety-histogram).

### To render the Safety Histogram with default settings using the example data:

```
library(safetyexploreR)
safetyHistogram(data=ADBDS)
```

### Note that the Safety Histogram can be used within Shiny applications using the available output and render functions.