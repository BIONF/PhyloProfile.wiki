# Working with NCBI taxonomy in PhyloProfile

## Update, reset, import and export taxonomy database
PhyloProfile utilises the taxonomy information from the [NCBI Taxonomy database](https://www.ncbi.nlm.nih.gov/taxonomy) to provide several related features, such as sorting the input taxa based on the selected reference species, compress the resolution of the phylogenetic profile to the higher taxonomy ranks, or to sub-select taxa that are belong to a specified species domain. 

The taxonomy information in PhyloProfile is stored in different files within the /R/library/PhyloProfile/PhyloProfile/data folder. To check where PhyloProfile package is installed, im R Terminal type
```
find.package("PhyloProfile")
```

Two most important files are the **preProcessedTaxonomy.txt** and **taxonomyMatrix.txt**
- **preProcessedTaxonomy.txt** file stored a local NCBI taxonomy database, pre-processed from the [taxdmp](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/) files
- **taxonomyMatrix.txt** file is used for sorting the input taxa in the profile plot as well as dynamically changing the working systematic rank. By default, this file has the info for the [QfO reference species](https://www.ebi.ac.uk/reference_proteomes/)

![Screenshot 2023-05-09 at 09 55 17](https://user-images.githubusercontent.com/19269760/237036514-f9459d44-0028-40ee-a683-4dfcd854ceea.png)

If your phylogenetic profiles contains taxa that are not part of that set, the new taxa will need to be parsed. Normally, if the new taxa can be found in the **preProcessedTaxonomy.txt**, you can easily parse the taxonomy info for those taxa by clicking on `Parse taxonomoy info` button in the Shiny App of PhyloProfile. In case your pre-processing NCBI taxonomy database is out-of-date and some of the new taxa are not in that old database, you will see the `Add taxonomy info` button instead. You have to either manually add those taxa using the `Add taxonomy info` button, or update the **preProcessedTaxonomy.txt** file by using the function _**Update NCBI taxonomy DB**_. This task will take some minutes depending on your internet connection. So, please be patient and wait until the process is done!

Whenever a new taxon is added into the taxonomy data of PhyloProfile, the taxonomy files will be changed. If you encounter any troubles related to the taxonomy, such as error by parsing new taxa, not all input taxa can be found, the order of your taxa in the profile plot looks weird, etc., you should _**Reset the NCBI taxonomy DB**_.

You can also _**Export taxonomy DB files**_ of your current working project for backing up.

Last but not least, you can _**Import taxonomy DB files**_ from your old analyses to PhyloProfile by providing the folder that contains these files: **newTaxa.txt**, **idList.txt**, **rankList.txt**, **taxonNamesReduced.txt**, **taxonomyMatrix.txt** and **preCalcTree.nw** (optional).

## Working with taxa that do not have NCBI taxonomy IDs

![Alt Text](https://media.giphy.com/media/hvN3SkNMRSB7mZa8JL/giphy.gif)

## How PhyloProfile sorts taxa

![Alt Text](https://media.giphy.com/media/hvN3SkNMRSB7mZa8JL/giphy.gif)
