# Working with NCBI taxonomy in PhyloProfile

PhyloProfile utilises the taxonomy information from the [NCBI Taxonomy database](https://www.ncbi.nlm.nih.gov/taxonomy) to provide several related features, such as sorting the input taxa based on the selected reference species, compress the resolution of the phylogenetic profile to the higher taxonomy ranks, or to sub-select taxa that are belong to a specified species domain. 

<p align="center">
  <img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/53f4f779-9911-4c8a-a09e-5ee1f3373860">
</p>

The taxonomy information in PhyloProfile is stored in different files within the **/R/library/PhyloProfile/PhyloProfile/data** folder. To check where PhyloProfile package is installed, im R Terminal type
```
find.package("PhyloProfile")
```

Two most important files are the **preProcessedTaxonomy.txt** and **taxonomyMatrix.txt**
- **preProcessedTaxonomy.txt** file stored a local NCBI taxonomy database, pre-processed from the [taxdmp](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/) files
- **taxonomyMatrix.txt** file is used for sorting the input taxa in the profile plot as well as dynamically changing the working systematic rank. By default, this file has the info for the [QfO reference species](https://www.ebi.ac.uk/reference_proteomes/)


## Update, reset, import and export taxonomy database

![Screenshot 2023-05-09 at 09 55 17](https://user-images.githubusercontent.com/19269760/237036514-f9459d44-0028-40ee-a683-4dfcd854ceea.png)

### Update the taxonomy DB
If your phylogenetic profiles include taxa not present in the set, you need to parse the new taxa. If the new taxa are found in the **preProcessedTaxonomy.txt** file, the taxonomy information can be easily parsed. To do this, you can click on the `Parse taxonomy info` button in the PhyloProfile Shiny App. However, if some of the new taxa are not in the outdated pre-processing NCBI taxonomy database, you will see the `Add taxonomy info` button instead (). In this case, you can manually add the taxa or update the **preProcessedTaxonomy.txt** file using the _**Update NCBI taxonomy DB**_ function. The updating process may take a few minutes depending on your internet connection, so please be patient and wait until it is completed.

*Note: this does not apply for working with taxa that do not have a valid NCBI taxonomy ID. In that case, please [check this post](https://github.com/BIONF/PhyloProfile/wiki/PhyloProfile-and-the-NCBI-taxonomy-database#working-with-taxa-that-do-not-have-ncbi-taxonomy-ids).*

### Reset the taxonomy DB

If you experience any issues related to taxonomy in PhyloProfile, such as errors in parsing new taxa, missing input taxa, or unusual ordering of taxa in the profile plot, you should consider resetting the NCBI taxonomy database using the `Reset NCBI taxonomy DB` function.

### Import and export taxonomy DB

The taxonomy database files (**newTaxa.txt**, **idList.txt**, **rankList.txt**, **taxonNamesReduced.txt**, **taxonomyMatrix.txt** and **preCalcTree.nw** if available) of the current working project can be export to another location for backing up or reusing later using the `Export taxonomy DB files` function.

From the version 1.14.3, you will have an option to use your exported taxonomy DB, without the need of replacing the data in the default location (**/R/library/PhyloProfile/PhyloProfile/data**). 

<p align="center">
  <img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/4090a268-7dfb-4622-b56a-8f74b7598bed">
</p>

However, if you don't want to give the path to your customised taxonomy DB every time working with PhyloProfile, you can use the function `Import taxonomy DB files` to overwrite the default data with yours.

## Working with taxa that do not have NCBI taxonomy IDs

![Alt Text](https://media.giphy.com/media/hvN3SkNMRSB7mZa8JL/giphy.gif)

## How PhyloProfile sorts taxa

<p align="center">
  <img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/39cf72db-f7f6-4d62-be67-d1bcc8ee0a9f">
</p>

PhyloProfile first downloads data from the [NCBI taxonomy database](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdmp.zip) and processes it to generate the **preProcessedTaxonomy.txt** file. This file is in a tab-delimited format and contains the taxonomy ID, scientific name, taxonomy rank, and the parent rank's directed ID for each node.

Next, PhyloProfile retrieves the complete taxonomy hierarchy string for each input species. This hierarchy includes all 42 defined ranks (e.g., strain, subspecies, species, genus) with fixed positions, as well as "undefined" ranks (e.g., clade, section, subsection) that can appear multiple times and in different positions. These undefined ranks are referred to as norank. The rank names and IDs for both defined and undefined ranks are stored in the **rankList.txt** and **idList.txt** files.

<p align="center">
  <img width="600" alt="image" src="https://user-images.githubusercontent.com/19269760/118884717-201aeb00-b8f7-11eb-8350-27f2ed908329.png">
</p>

PhyloProfile utilizes the **rankList.txt** and **idList.txt** files to align all the taxonomy hierarchy strings, resulting in the **taxonomyMatrix.txt** file. In this process, missing ranks or IDs for each taxon are filled in with the previously available ones. This ensures that all taxa have taxonomy strings of the same length, which facilitates the reconstruction of the NCBI taxonomy tree. We have first using this algorithm to improve the `class2tree` function of the [taxize](https://f1000research.com/articles/2-191) R package, before implemented it into PhyloProfile. This approach improves the resolution of the taxonomy tree and results in a more accurate sorting of taxa in the phylogenetic profile.

<p align="center">
  <img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/589e8a9e-26b6-41d4-a008-aa35707f881c">
</p>
