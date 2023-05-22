# Working with NCBI taxonomy in PhyloProfile

PhyloProfile utilises the taxonomy information from the [NCBI Taxonomy database](https://www.ncbi.nlm.nih.gov/taxonomy) to provide several related features, such as sorting the input taxa based on the selected reference species, compress the resolution of the phylogenetic profile to the higher taxonomy ranks, or to sub-select taxa that are belong to a specified species domain. 

<img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/53f4f779-9911-4c8a-a09e-5ee1f3373860">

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

<img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/4090a268-7dfb-4622-b56a-8f74b7598bed">

However, if you don't want to give the path to your customised taxonomy DB every time working with PhyloProfile, you can use the function `Import taxonomy DB files` to overwrite the default data with yours.

## Working with taxa that do not have NCBI taxonomy IDs

![Alt Text](https://media.giphy.com/media/hvN3SkNMRSB7mZa8JL/giphy.gif)

## How PhyloProfile sorts taxa

![Alt Text](https://media.giphy.com/media/hvN3SkNMRSB7mZa8JL/giphy.gif)

<img width="600" alt="image" src="https://github.com/BIONF/PhyloProfile/assets/19269760/39cf72db-f7f6-4d62-be67-d1bcc8ee0a9f">

First, PhyloProfile will download the data from NCBI taxonomy database, process the data to create the preProcessedTaxonomy.txt file, a tab-delimited file that contains the taxonomy ID, the corresponding scientific name, the taxonomy rank and the directed ID of the parent rank of that node.

Then, PhyloProfile will retrieve the complete taxonomy hierarchy string for each of the input species, including all 42 defined ranks (e.g. strain, subspecies, species, genus,...), where their relative positions in the hierarchy are fixed, and the "undefined" ranks (e.g. clade, section, subsection), which can appear multiple times and in different positions in the hierarchy string. We name those undefined ranks as *norank*. These hierarchy string including both the rank names and IDs are stored in the **rankList.txt** and **idList.txt** files.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/19269760/118884717-201aeb00-b8f7-11eb-8350-27f2ed908329.png">

Using the **rankList.txt** and **idList.txt** files, PhyloProfile align all the hierarchy taxonomy strings to create the **taxonomyMatrix.txt** file. The missing ranks/IDs for each taxa will be complement by the previous available one. By this way, we make sure that all the taxa will have taxonomy strings with the same length. This helps to resolve the reconstructing of the NCBI taxonomy tree. We have implemented this algorithm into the [taxize](https://f1000research.com/articles/2-191) R package. 