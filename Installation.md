Table of Contents
=================
   * [Install R](#install-r)
   * [Install using BiocManager](#install-using-biocmanager)
   * [Install using devtools](#install-using-devtools)
   * [Start PhyloProfile GUI tool](#start-phyloprofile-gui-tool)
   * [Run PhyloProfile Docker image](#run-phyloprofile-docker-image)
   * [Troubleshooting](#troubleshooting)
      * [Independent packages cannot be installed](#independent-packages-cannot-be-installed)
      * [Vignettes cannot be installed](#vignettes-cannot-be-installed)
      * [The startup takes ages](#the-startup-takes-ages)
      * [Python dependencies for OMA parsing scripts](#python-dependencies-for-oma-parsing-scripts)

# Install R
*PhyloProfile* requires [R](https://cran.r-project.org) (version ≥ 3.6.0). Please install or update R on your computer before continue.

* [R for Linux](https://cran.r-project.org/bin/linux/)
* [R for Mac OS](https://cran.r-project.org/bin/macosx/)
* [R for Windows](https://cran.r-project.org/bin/windows/base/)

# Install using BiocManager
*PhyloProfile* is available at [Bioconductor](https://bioconductor.org/packages/PhyloProfile). To install *PhyloProfile*, start R (version ≥ 3.6.0) and enter:

```r
if (!requireNamespace("BiocManager", quitely = TRUE))
    install.packages("BiocManager")
BiocManager::install("PhyloProfile")
```

To install the development version of PhyloProfile, please use the [devel version](https://bioconductor.org/developers/how-to/useDevel/) of Bioconductor:
```r
if (!requireNamespace("BiocManager", quitely = TRUE))
    install.packages("BiocManager")
BiocManager::install(version='devel')
BiocManager::install("PhyloProfile")
```

# Install using devtools
To install the dev version from [github](https://github.com/BIONF/PhyloProfile):

```r
if (!requireNamespace("devtools"))
    install.packages("devtools", repos = "http://cran.us.r-project.org")

devtools::install_github(
    "bionf/PhyloProfile",
    INSTALL_opts = c('--no-lock'),
    build_vignettes = TRUE
)
```

Since *PhyloProfile* comes together with a data packages called __*PhyloProfileData*__ that contains two demo data sets to illustrate
running and analysing phylogenetic profiles using the *PhyloProfile* tool, you will need to install this data package if you want to use those demo data. *(NOTE: *PhyloProfileData* will be automatically installed together with *PhyloProfile* if you install PhyloProfile via BiocManager)*

```r
if (!requireNamespace("BiocManager", quitely = TRUE))
    install.packages("BiocManager")
BiocManager::install("PhyloProfileData")
```
or

```r
if (!requireNamespace("BiocManager", quitely = TRUE))
    install.packages("BiocManager")
BiocManager::install(version='devel')
BiocManager::install("PhyloProfileData")
```

_**For Windows Users:**_

Please run R as administrator in order to install the libraries into R library path.

In some cases, you need to install *bindrcpp* before installing *PhyloProfile*.
```r
install.packages("bindrcpp", repos = "http://cran.us.r-project.org")
```
Then follow the steps described above to install *PhyloProfile*.

# Start PhyloProfile GUI tool
```r
library(PhyloProfile)
runPhyloProfile()
```
Check your web browser, *PhyloProfile* will be displayed there ;-) For the first time running, the tool will download a [pre-caculated taxonomy data](https://github.com/BIONF/phyloprofile-data). Please be patient until you see a message for uploading input files.

# Run PhyloProfile Docker image
A [Docker](https://www.docker.com/why-docker) image containing a ready-to-run PhyloProfile GUI tool is available at [Docker Hub](https://hub.docker.com/r/trvinh/phyloprofile). If you already have Docker, or if you don't want to install PhyloProfile by yourself, you can retrieve and use this Docker image by following these steps:
1. [Install Docker](https://docs.docker.com/install/)
2. Run Docker
3. Open the terminal and use this command to pull and run the latest version of PhyloProfile image
```
docker run -p 8080:80 trvinh/phyloprofile
```
4. Open a web browser and start PhyloProfile by using this address
```
localhost:8080
```

# Troubleshooting
## Independent packages cannot be installed

If for any reasons some packages cannot be installed automatically (in case you are installing *PhyloProfile* with devtools::install_github), please do the installation by yourself using the instruction:

```r
# Get list of missing packages
packages <- c(
	"ape", "bioDist", "BiocStyle", "Biostrings", "Cairo", "colourpicker",
	"data.table", "energy", "ExperimentHub", "ggplot2", "grDevices", "grid",
	"gridExtra", "pbapply", "RColorBrewer", "shiny", "shinyBS",
	"shinycssloaders", "shinyjs", "stats", "utils", "OmaDB", "plyr", "xml2",
	"zoo"
)
missingPkg <- packages[!packages %in% rownames(installed.packages())]
missingPkg

# Then install the missing packages
install.packages(missingPkg, dependencies = TRUE, repos="http://cran.us.r-project.org")
```

## Vignettes cannot be installed
The installation of PhyloProfile can be terminated due to the unsuccessful generation of the vignettes (e.g. due to missing X11 fonts). In this case, you can turn off the option to create the vignettes while installing the tool by setting `build_vignettes = FALSE` or just remove this option. For example:

```r
devtools::install_github("bionf/phyloprofile", INSTALL_opts = c('--no-lock'), build_vignettes = FALSE)
```

## The startup takes ages
For the first time running, the tool will download and process the complete [NCBI taxonomy database](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdmp.zip) into a readable format for PhyloProfile. Please be patient until you see a message for uploading input files. It will take normally less than 2 minutes.

If it takes more than 5 minutes (depend on how fast your internet connection is), or you just don't want to wait, you can manually do this task by following these commands:

```r
# Download and preprocess NCBI taxonomy information
library(PhyloProfile)
preProcessedTaxonomy <- processNcbiTaxonomy()
# Find the library path, where PhyloProfile has been installed and identify an output file there
path <- find.package("PhyloProfile")
outFile <- paste0(path, "/PhyloProfile/data/preProcessedTaxonomy.txt")
# Write the preprocessed taxonomy file into PhyloProfile data folder
write.table(
	preProcessedTaxonomy,
	file = outFile,
	col.names = TRUE,
	row.names = FALSE,
	quote = FALSE,
	sep = "\t"
)
```

## Python dependencies for OMA parsing scripts
Converting *OrthoXML* files to an input that works with *PhyloProfile* or manually downloading OMA data is right now done with *Python* scripts (`data/convert_oma_standalone_orthoxml.pl` or `data/get_oma_browser.py`), which come with their own dependencies.

- [`lxml`](https://pypi.python.org/pypi/lxml)
- [`BeautifulSoup4`](https://pypi.python.org/pypi/beautifulsoup4)

These can be installed with `pip install bs4` and `pip install lxml`.

Additionally, if you want to use `scripts/get_oma_browser.py` to get OMA Orthologous Proteins from OMA Browser, you need to install the [Core API Library](https://github.com/core-api/python-client) with `pip install coreapi`.
