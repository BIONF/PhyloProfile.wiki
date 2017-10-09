---
**\* If you need more information, please read our [complete walkthrough slides](http://bionf.github.io/PhyloProfile/slides/#/).**

---

*PhyloProfile* comes with some test data that you can use to fully explore the functionality. 

In `data/demo/` you can find some test data to see how the files should look like:
- `test.main.wide`: Use this as the *Main input* file on the *Input & settings* page after starting *PhyloProfile*. It contains 3 information: `Ortholog ID # Feature architecture similarity score # Traceability score`.
- `test.main.long`: This is the same as `test.main` but in long format.
- `test.main.xml`: This is the same input file in OrthoXML format.
- `domain_files/*.domains`: This folder contains the feature architecture data (e.g. Pfam domains) that you can optionally give under the *Additional annotation input* upload on the *Input & settings* page after startup.
- `fasta_files/*.fa`: This folder contains sequence fasta files that can be optionally given under the *FASTA config* option on the *Input & settings" page.
- `test.geneList`: After doing the initial plot with the files above you can use this file on the *Customized profile* tab to sub-select for only the genes present in this file.
- `test.taxaList`: This contains list of taxon names. Use this to test the function of fetching NCBI taxonomy IDs, which can be found in *Function* tab.

## Starting PhyloProfile
For a start we can upload our `test.main.long` as shown below. As we also have domain annotations we can specify the folder `data/demo/domain_files` where to find them as well on the main page of the application.

![](https://github.com/BIONF/PhyloProfile/blob/master/www/pic_input.png)

After we explore our initial phylogenetic profile we want to subselect only a list of genes of interest. In the `Customized Profile` tab we can click `Browse` to upload our `test.geneList` that contains our genes of interest and thus filter the profile down to these.

![](https://github.com/BIONF/PhyloProfile/blob/master/www/pic_customized.png)

If we have new taxa, for which we don't have the NCBI Taxonomy-IDs yet, as given in `test.taxaList`, we can try to automatically resolve these new names using the R-package `taxize`. Navigating to the `Function` tab we select `Search for NCBI Taxonomy IDs` and upload the file. `taxize` will then retrieve the corresponding NCBI-Taxonomy IDs, resolving typos and ambiguities as good as possible. This will allow us to use new taxa in *PhyloProfile*

![](https://github.com/BIONF/PhyloProfile/blob/master/www/pic_taxaIDsearch.png)

## [Read the complete walkthrough for more detail](http://bionf.github.io/PhyloProfile/slides/#/)