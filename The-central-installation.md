__*(For internal use only!)*__

First, you need to activate the pre-installed PhyloProfile environment, either using Conplex

or 

```
conda activate /home/worker/envs/phyloprofile_v1.16
```

Then, go to **R terminal** and start PhyloProfile as usual

```
library(PhyloProfile)
runPhyloProfile()
```

Before uploading your input for PhyloProfile, you need to make a copy of the taxonomy database to your working directory, where you have the full access and writing permission. 

Go to menu `Function` -> `NCBI taxonomy data`, select `Export taxonomy DB files`, choose your working directory and click 'Do export' to save the taxonomy DB to that folder.

![image](https://github.com/BIONF/PhyloProfile/assets/19269760/eafd9bab-fd42-4ebd-b38e-ac283b8f7c0e)

Then, go back to the `Input and settings` menu, give the path to your downloaded taxonomy DB into the `Taxonomy DB location`

![image](https://github.com/BIONF/PhyloProfile/assets/19269760/2acda7e5-a10a-4df8-bccf-109ed752f37a)

Now you can input your phylogenetic profiles ;-) 

**NOTE: Whenever your start a new session of PhyloProfile, please specify the path to your own taxonomy database first before uploading the input files. You can save individual taxonomy database for each taxon set to optimize the use of these databases!**