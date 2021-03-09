Example of using R devtools package to install the branch with the current test version.

    devtools::install_github(
      repo = "robpayn/disco",  
      ref = "test_v0.2",  
      subdir = "pkg",  
      force = TRUE,  
      build = TRUE  
    )

