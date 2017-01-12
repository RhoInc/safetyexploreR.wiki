## Create an AE Explorer using R. Information about this widget and details of its build can be found on the Rho AE Explorer [Github page](https://github.com/RhoInc/aeexplorer).

### Data Specifications

Function accepts a data frame containing the adverse events data.  Required columns include: 

- `USUBJID` (unique subject ID)
- `AEBODSYS` (higher-level term)
- `AEDECOD` (lower-level term) 
- `ARM` (treatment group)

### To render the AE Explorer:

```
library(safetyexploreR)
aeExplorer(data=data)
```

### Note that the AE Explorer can be used within Shiny applications using the available output and render functions.

