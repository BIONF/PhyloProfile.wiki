Table of Contents
=================
   * [Install R](#install-r)
   * [Install using BiocManager](#install-using-biocmanager)
   * [Install using remotes](#install-using-remotes)
   * [Install using devtools](#install-using-devtools)
   * [Install within a conda environment](#install-within-a-conda-environment)
   * [Install from source](#install-from-source)
   * [Start PhyloProfile GUI tool](#start-phyloprofile-gui-tool)
   * [Run PhyloProfile Docker image](#run-phyloprofile-docker-image)
   * [Troubleshooting](#troubleshooting)
      * [Problem with Cairo library](#problem-with-cairo-library)
      * [Independent packages cannot be installed](#independent-packages-cannot-be-installed)
      * [Error 'browser' must be a non-empty chracter string](#Error-browser-must-be-a-non-empty-chracter-string)
      * [Vignettes cannot be installed](#vignettes-cannot-be-installed)
      * [The startup takes ages](#the-startup-takes-ages)
      * [Python dependencies for OMA parsing scripts](#python-dependencies-for-oma-parsing-scripts)



# Install R
*PhyloProfile* requires [R](https://cran.r-project.org) (please use the latest R stable version as being shown [here](https://bioconductor.org/packages/release/bioc/html/PhyloProfile.html)). Please install or update R on your computer before continue.

* [R for Linux](https://cran.r-project.org/bin/linux/)
* [R for Mac OS](https://cran.r-project.org/bin/macosx/)
* [R for Windows](https://cran.r-project.org/bin/windows/base/)

# Install using BiocManager
*PhyloProfile* is available at [Bioconductor](https://bioconductor.org/packages/PhyloProfile) version ≥ 3.10. To install *PhyloProfile*, start R and enter:

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("PhyloProfile")
```

To install the development version of PhyloProfile, please use the [devel version](https://bioconductor.org/developers/how-to/useDevel/) of Bioconductor:
```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(version='devel')
BiocManager::install("PhyloProfile")
```

# Install using remotes
To install the dev version from [github](https://github.com/BIONF/PhyloProfile):

```r
if (!requireNamespace("remotes"))
    install.packages("remotes", repos = "http://cran.us.r-project.org")

remotes::install_github(
    "bionf/PhyloProfile",
    INSTALL_opts = c('--no-lock')
)
```

# Install using devtools
Another option beside *remotes* is using *devtools* to install the dev version from [github](https://github.com/BIONF/PhyloProfile):

```r
if (!requireNamespace("devtools"))
    install.packages("devtools", repos = "http://cran.us.r-project.org")

devtools::install_github(
    "bionf/PhyloProfile",
    INSTALL_opts = c('--no-lock')
)
```

Since *PhyloProfile* comes together with a data packages called __*PhyloProfileData*__ that contains two demo data sets to illustrate
running and analysing phylogenetic profiles using the *PhyloProfile* tool, you will need to install this data package if you want to use those demo data. *(NOTE: *PhyloProfileData* will be automatically installed together with *PhyloProfile* if you install PhyloProfile via BiocManager)*

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("PhyloProfileData")
```
or

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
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

# Install within a conda environment

__*NOTE: although you can install the bioconda version of PhyloProfile, but this is not recommended, since it could be outdated in comparison to the one in Bioconductor. The best practical way is to create a conda environment with R:*__

```
conda install r-base pkg-config gsl lxml
```
__*and [install PhyloProfile using BiocManager](#install-using-biocmanager)!*__

*PhyloProfile* can also be installed within a [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/) environment. First, add [bioconda](https://bioconda.github.io/user/install.html#set-up-channels) to the list of your conda channels:
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
then install *PhyloProfile* using the standard `conda install` command:
```
conda install bioconductor-phyloprofile
```

This installation step can take a while regardless of the method used, as all necessary dependencies will be downloaded and installed automatically. *(Note: Depending on your system this sometimes fails, please check the console log for error messages concerning the dependency installation)*

# Install from source

If none of the above methods work for you, the last option to install PhyloProfile is to download the source code and install it from source:

```
install.packages(/path/to/downloaded/PhyloProfile/, repos = NULL, type="source")
``` 

However, when using this method, you will need to install all dependencies manually.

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
## Problem with Cairo library
*Since v0.99.27 Cairo has been removed from the dependency list, so you shouldn't have problem with installing Cairo package anymore. However, if the font in your plots looks awful as being shown in the following figure, you should [install R Cairo library](https://github.com/BIONF/PhyloProfile/wiki/FAQ#font-of-plots-look-awful)!*

![](images/font_linux.png)

In some situations, the installation of *PhyloProfile* is aborted because the [R Cairo package](https://cran.rstudio.com/web/packages/Cairo/index.html) cannot be installed (e.g. due to missing of `cairo.h` file). If you encounter this problem, you can try these solutions:

### 1. Re-install R from source with the options to enable `cairo` and `X11`

*For Linux:*

__*Remember to change USERNAME from the following commands to your actual username*__

```
wget https://ftp.gwdg.de/pub/misc/cran/src/base/R-3/R-3.6.1.tar.gz
tar xvfz R-3.6.1.tar.gz
cd R-3.6.1
./configure --prefix=/home/USERNAME/R/3.6.1 --enable-memory-profiling --enable-R-shlib --with-blas --with-cairo --with-lapack --with-x=yes
make -j4
make install
```

Then append path of newly installed R into `~/.bashrc` file
```
export LD_LIBRARY_PATH=/home/USERNAME/R/3.6.1/lib:$LD_LIBRARY_PATH
export MANPATH=/home/USERNAME/R/3.6.1/man:$MANPATH
export JAVA_HOME=/share/applications/java/java8
export PATH=/home/USERNAME/R/3.6.1/bin:$JAVA_HOME/bin:$PATH
```
Source the `~/.bashrc` to make changes
```
source ~/.bashrc
```

*For Mac:*
Download the installation file from https://cran.r-project.org/bin/macosx/ and follow the instruction there. Normally `cairo` and `X11` will be automatically activated.

*For Windows:*
Do the same as for Mac OS. The link to download R installation file is https://cran.r-project.org/bin/windows/base/.

### 2. Install `cairo` library from source

*For Linux:*
```
sudo apt-get install libcairo2-dev
```
*For Mac:*
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
brew install cairo
```
If that cannot help, try to install X11 for Mac, which is called [xQuartz](https://www.xquartz.org/). It should always solve the problem!

*For Windows:* install [GTK+ toolkit](https://www.gtk.org/download/)

If all above steps does not work, you can try to install dev version of `cairo` library from [source](https://www.cairographics.org/download/) using this [instruction](https://www.cairographics.org/download/).

You can check if cairo and X11 are available in R by going to R terminal and type `capabilities()`. If you see `TRUE` for cairo and X11, they are ready to use.
```
> capabilities()
       jpeg         png        tiff       tcltk         X11        aqua
       TRUE        TRUE        TRUE        TRUE        TRUE        TRUE
   http/ftp     sockets      libxml        fifo      cledit       iconv
       TRUE        TRUE        TRUE        TRUE        TRUE        TRUE
        NLS     profmem       cairo         ICU long.double     libcurl
       TRUE        TRUE        TRUE        TRUE        TRUE        TRUE
```

If not, you would probably still need to enable them for R (follow the solution for _**[Re-install R from source with the options to enable `cairo` and `X11`](#1-re-install-r-from-source-with-the-options-to-enable-cairo-and-x11)**_).


## Independent packages cannot be installed

If for any reasons some packages cannot be installed automatically (in case you are installing *PhyloProfile* with devtools::install_github), please do the installation by yourself using the instruction:

```r
# Get list of missing packages
packages <- c(
	"ape","bioDist","BiocStyle","Biostrings","colourpicker","data.table","dplyr","DT",
	"energy","ExperimentHub","extrafont","ggplot2","gridExtra","pbapply","RColorBrewer",
	"RCurl","scattermore","shiny","shinyBS","shinycssloaders","shinyFiles","shinyjs",
	"stringr","umap","xml2","zoo","yaml"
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

## Error 'browser' must be a non-empty chracter string

If you installed PhyloProfile (with one of the methods above) directly in R terminal within a conda environment but without using `conda install`, you would probable need to set the R_BROWSER environment variable by yourself to run PhyloProfile (or any functions that will open up a web browser tab). Write this line in the `~/.bashrc` (or `~/.bash_profile` for macOS)
```
export R_BROWSER=${R_BROWSER-'firefox'}
```
Restart the terminal (or use `source ~/.bashrc` and restart the R session), now your default browser (FireFox in this example) will be good to be used. If not, please read [our FAQ](https://github.com/BIONF/PhyloProfile/wiki/FAQ#phyloprofile-cannot-be-opened).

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
