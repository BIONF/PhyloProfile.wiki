There are some known reasons why *PhyloProfile* might give you an error message. Most often this will be related to input data that is not complete or cannot be fully read by R. Find some potential errors and solutions to them below.

- [I get an error while parsing an *orthoXML* input file](#i-get-an-error-while-parsing-an-orthoxml-input-file)
- [The download function does not work](#the-download-function-does-not-work)
- [Errors while plotting](#errors-while-plotting)
  * [Error: arguments imply differing number of rows: 0, 1](#error-arguments-imply-differing-number-of-rows-0-1)
  * [Error: id variables not found in data: geneID](#error-id-variables-not-found-in-data-geneid)
  * [Error: no rows to aggregate](#error-no-rows-to-aggregate)
  * [Error: second argument must be a list](#error-second-argument-must-be-a-list)
  * [Error in if: missing value where TRUE/FALSE needed](#error-in-if-missing-value-where-truefalse-needed)
- [Errors by showing Point\'s info](#errors-by-showing-points-info)
  * [Error: argument is of length zero](#error-argument-is-of-length-zero)
- [Errors by plotting domain architecture](#errors-by-plotting-domain-architecture)
  * [Error: Aesthetics must be either length 1 or the same as the data (1): x, y, yend, xend](#error-aesthetics-must-be-either-length-1-or-the-same-as-the-data-1-x-y-yend-xend)
- [My bug is missing!](#my-bug-is-missing)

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
The header of gene column in your input file has to be "geneID" for *PhyloProfile* to recognize it.

## Error: no rows to aggregate
This can happen if your input data contains a column for additional information that is completely empty or full of `NA`s. If that is the case, please remove the column or replace the NA with other values. If this is not the problem, you have found a new bug. Please be in touch ;)

## Error: second argument must be a list
Please check if any of input genes are absent in all taxa, i.e. the complete row is filled with NA. The tool, unfortunately, does not accept these genes. Remove the corresponding rows and try again.

## Error in if: missing value where TRUE/FALSE needed
This happens if we fail to fetch the taxonomy information. This problem is mostly caused by missing taxonomy information in the data/taxonID.list.fullRankID file. One solution could be: remove data/taxonID.list.fullRankID file and restart the tool in order to reset that taxonomy file.

# Errors by showing Point\'s info
## Error: argument is of length zero
Sometimes things go weird. Reselect the taxon/supertaxon that you want to highlight and it will work again.

# Errors by plotting domain architecture
## Error: Aesthetics must be either length 1 or the same as the data (1): x, y, yend, xend
Please check whether the ID of the selected sequence (that is shown as orthoID in the *Detailed Plot*) is present in the domain input file. This error is usually caused by the missing ID in the domain input file.


# My bug is missing!
Please [open an issue on GitHub](https://github.com/BIONF/PhyloProfile/issues/new) or contact us via email at tran@bio.uni-frankfurt.de.