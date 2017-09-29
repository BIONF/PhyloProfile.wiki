The installation of *PhyloProfile* should be straight-forward and not require more than a working installation of *R*. Clone the repository and start the main script: 
```
git clone https://github.com/BIONF/phyloprofile
cd PhyloProfile
Rscript phyloprofile.R
```
This should automatically install all *R*-dependencies that *PhyloProfile* needs (thus the first start will potentially take a while). Once all modules are installed your web browser should open and you can try it out right away with the demo data. Depending on your system *R* might complain about non-R libraries missing. Depending on your system these can be installed with `apt-get`, `brew`, `conda` or your package manager of choice. 

## Further dependencies
Converting *OrthoXML* files to an input that works with *PhyloProfile* is right now done with *Python* scripts, which come with their own dependencies. 

- [`lxml`](https://pypi.python.org/pypi/lxml)
- [`BeautifulSoup4`](https://pypi.python.org/pypi/beautifulsoup4)

These can be installed with `pip install bs4` and `pip install lxml`.