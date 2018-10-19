The installation of *PhyloProfile* should be straight-forward and not require more than a working installation of *R*. Clone the repository and start the main script:
```
git clone https://github.com/BIONF/phyloprofile
cd PhyloProfile
Rscript phyloprofile.R
```
This should automatically install all *R*-dependencies that *PhyloProfile* needs (thus the first start will potentially take a while). Once all modules are installed your web browser should open and you can try it out right away with the demo data. Depending on your system *R* might complain about non-R libraries missing. Depending on your system these can be installed with `apt-get`, `brew`, `conda` or your package manager of choice.

**If for any reasons some packages cannot be installed automatically, please do the installation by yourself using the instruction:*

- To check missing packages, in **R console** run:
	```
	packages <- c("shiny", "shinyBS", "shinyjs", "colourpicker", "DT", "devtools", "ggplot2", "reshape2",  "plyr", "dplyr", "tidyr", "scales", "grid",  "gridExtra", "ape", "stringr", "gtable",  "dendextend", "ggdendro", "gplots", "data.table",  "taxize", "zoo", "RCurl", "energy", "svMisc", "jmuOutlier", "RColorBrewer")
	missingPkg <- packages[!packages %in% rownames(installed.packages())]
	missingPkg
	```
- then install missing packages:
	```
	install.packages(missingPkg, dependencies = TRUE, repos="http://cran.us.r-project.org")
	```
	(or install each single package by `install.packages("packageName")`)


## Further dependencies
Converting *OrthoXML* files to an input that works with *PhyloProfile* or manually downloading OMA data is right now done with *Python* scripts (`data/convert_oma_standalone_orthoxml.pl` or `data/get_oma_browser.py`), which come with their own dependencies.

- [`lxml`](https://pypi.python.org/pypi/lxml)
- [`BeautifulSoup4`](https://pypi.python.org/pypi/beautifulsoup4)

These can be installed with `pip install bs4` and `pip install lxml`.

Additionally, if you want to use `scripts/get_oma_browser.py` to get OMA Orthologous Proteins from OMA Browser, you need to install the [Core API Library](https://github.com/core-api/python-client) with `pip install coreapi`.