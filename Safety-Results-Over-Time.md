## Create a Safety Results Over Time chart using R. Information about this widget and details of its build can be found on the Rho Safety Results Over Time [Github page](https://github.com/RhoInc/safety-results-over-time).

### To render the Safety Results Over Time chart with default settings using the example data:

```
library(safetyexploreR)
safetyResultsOverTime(data=ADBDS)
```

### Note that the Safety Results Over Time chart can be used within Shiny applications using the available output and render functions.