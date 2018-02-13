There are some known reasons why *PhyloProfile* might give you an error message. Most often this will be related to input data that is not complete or cannot be fully read by R. Find some potential errors and solutions to them below.

* [ERROR Rows have unequal length](#error-rows-have-unequal-length)
* [I get an error while parsing an <em>orthoXML</em> input file](#i-get-an-error-while-parsing-an-orthoxml-input-file)
* [The download function does not work](#the-download-function-does-not-work)
* [Errors while plotting](#errors-while-plotting)
	 * [Error: arguments imply differing number of rows: 0, 1](#error-arguments-imply-differing-number-of-rows-0-1)
	 * [Error: id variables not found in data: geneID](#error-id-variables-not-found-in-data-geneid)
	 * [Error: no rows to aggregate](#error-no-rows-to-aggregate)
	 * [Error: second argument must be a list](#error-second-argument-must-be-a-list)
	 * [Error in if: missing value where TRUE/FALSE needed](#error-in-if-missing-value-where-truefalse-needed)
	 * [Plots keep refreshing constantly](#plots-keep-refreshing-constantly)
* [Errors by showing Point's info](#errors-by-showing-points-info)
	 * [Error: argument is of length zero](#error-argument-is-of-length-zero)
* [Errors by plotting domain architecture](#errors-by-plotting-domain-architecture)
	 * [Error: Aesthetics must be either length 1 or the same as the data (1): x, y, yend, xend](#error-aesthetics-must-be-either-length-1-or-the-same-as-the-data-1-x-y-yend-xend)
* [My bug is missing!](#my-bug-is-missing)

# ERROR Rows have unequal length
If you upload input file in long or wide format, please make sure that all the rows have the same length!!

# I get an error while parsing an *orthoXML* input file
*OrthoXML* files are parsed by a script (`scripts/orthoxmlParser.py`). For now this is still a *Python* script and requires two libraries, *bs4* and *lxml*. Make sure these are installed if you want to use *OrthoXML* (`pip install bs4` and `pip install lxml` should do the trick).

If it still does not, please try to run the `scripts/orthoxmlParser.py -i yourInput.orthoxml` from the command line and save the output. If it still crashes please report a bug or [open an issue on GitHub](https://github.com/BIONF/PhyloProfile/issues/new) so that we can fix it.

As a last resort there is an alternative perl script (`perl scripts/orthoxmlParser.pl -i yourInput.orthoxml`) that you can try and which does not require any special libraries.

# The download function does not work
*Problem*: You clicked on the "Download plot" (or Download filtered data) button, entered a file name on to "Download file" window and clicked Save, but the file...was not saved :(

This happens if you run `phyloprofile.R` directly in *RStudio*. Click on `Open in Browser` to open *PhyloProfile* in your web browser. The download function should then work. This was reproduced on `Ubuntu 14.04 LTS` and it worked with *Firefox*. On MacOS this error wasn't observed so far.

# Errors while plotting
## Error: arguments imply differing number of rows: 0, 1
This can happen if your input matrix only contains one line. Check that your input data is formatted correctly.

## Error: id variables not found in data: geneID
The header of gene column in your input file (*only in long or wide [format](https://github.com/BIONF/PhyloProfile/wiki/Input-Data#long-format)*,) has to be "geneID" for *PhyloProfile* to recognize it.

## Error: no rows to aggregate
This can happen if (1) one column of the additional information in your *long* input data is completely empty or full of `NA`s; or (2) all cells in the *wide* input are `orthoID#NA#someValue` or `orthoID#someValue#NA`.
If that is the case, please remove the column (for *long* input) or all the NAs (for *wide* input, e.g. `orthoID#NA#someValue` -> `orthoID#someValue` or `orthoID#someValue#NA` -> `orthoID#someValue`) or replace the NAs with other values.
If this is not the problem, you have found a new bug. Please be in touch ;)

## Error: second argument must be a list
Please check if any of input genes are absent in all taxa, i.e. the complete row is filled with NA in *wide* input. The tool, unfortunately, does not accept these genes. Please remove those genes and try again.

## Error in if: missing value where TRUE/FALSE needed
This happens if we fail to fetch the taxonomy information. This problem is mostly caused by missing taxonomy information in one/some of the new input taxa and it leads to am empty row in the `data/taxonomyMatrix.txt` file.
One solution could be: remove `data/idList.txt`, `data/rankList.txt` and `data/taxonomyMatrix.txt` files -> restart the tool  -> those taxonomy info files will be reset.
Since the validity of taxon IDs are now being checked before processing, this error shouldn't be exist any more. However, if it happens to you, please let us know.

## Plots keep refreshing constantly
Due to unknown reasons, sometimes the profile (normally with customized profile) will keep refreshing constantly when you change the *"% of present taxa"*. In this case, we recommend you to turn off the _**Auto update plot**_ function (*on bottom left of the parameter panel*) until we find a better solution.

# Errors by showing Point's info
## Error: argument is of length zero
Sometimes things go weird. Reselect the taxon/supertaxon that you want to highlight and it will work again.

# Errors by plotting domain architecture
## Error: Aesthetics must be either length 1 or the same as the data (1): x, y, yend, xend
Please check whether the ID of the selected sequence (that is shown as orthoID in the *Detailed Plot*) is present in the domain input file. This error is usually caused by the missing ID in the domain input file. [Click here](https://github.com/BIONF/PhyloProfile/wiki/Input-Data#additional-ortholog-annotations-eg-domains) to see the valid format for domain files.


# My bug is missing!
Please [open an issue on GitHub](https://github.com/BIONF/PhyloProfile/issues/new) or contact us via email at tran@bio.uni-frankfurt.de.
