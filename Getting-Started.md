
### Open a GitHub account

...if you don't have one already. You can open an account [here](https://github.com/join). Then email Ben, Kate, or Robert and ask to be added to the `dsr` team on JGCRI.

### Install the GitHub desktop client

This can be downloaded [here](https://desktop.github.com).

### Install RStudio

The easiest environment for most people to use; it can be downloaded [here](https://www.rstudio.com/products/rstudio/download/). If you already have R installed, it needs to be version 3.2 or higher.

### Install required packages
```R
install.packages(c("devtools", "dplyr", "tidyr", "readr", "testthat", "assertthat", "roxygen2"))
devtools::install_github("krlmlr/mockr")
```

### Clone this repository to your computer

Go to https://github.com/jgcri/gcamdata and click the green "Clone or download" button. This should open and then save the repository in the GitHub desktop client.

### Open the RStudio project file

Open the `gcamdata`project file you just cloned and double-click the `gcamdata.Rproj` file. RStudio should open the project. Select the `Build->Build and Reload` menu item to build and load the `gcamdata` package into R. Then type 
```R
driver()
```
on the command line and watch the driver build the data system.

### Clone the original GCAM data system repository

Go to https://github.com/JGCRI/gcam-data-system-OLD and click the green "Clone or download" button. This should open and then save the repository in the GitHub desktop client.
