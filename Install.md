###  **Prerequisites**

1. **[R](https://www.r-project.org/) >= 3.6** 
 
2. The devtools library. Install from within R using normal package install procedure.

## **Installation of R package and dependencies**

For testing:
Install master directly from github using devtools. From the R console, run:
> devtools::install_github("USEPA/stateior")

For use for reporting results:
Install a release directly from github using devtools. From the R console, run:
> devtools::install_github("USEPA/stateior@v0.1.0")

where you can replace 'v0.1.0' with the version you wish to use under [Releases](https://github.com/USEPA/stateior/releases).

This should install all the necessary dependencies for you.

To uninstall, use the command:
>remove.packages("stateior")



