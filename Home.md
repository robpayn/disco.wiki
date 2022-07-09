Use R devtools package to install the branch with the current test version.

```
devtools::install_github(
  repo = "robpayn/disco",  
  ref = "test_v0.2",  
  subdir = "pkg",  
  force = TRUE,  
  build = TRUE  
)
```

Use R devtools package to install the last known stable version from the main.

```
devtools::install_github(
  repo = "robpayn/disco",  
  ref = "main",  
  subdir = "pkg",  
  force = TRUE,  
  build = TRUE  
)
```

This material is based upon work supported in part by the National Science Foundation EPSCoR Cooperative Agreement OIA-1757351.
Support for development of this software was also provided by a grant from the NSF DEB-LTREB program, award number 1655198.