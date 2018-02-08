This page provides an introductory tutorial on how to use PolySNPclust to cluster and call genotypes.

##  1. Exporting a GS (Genome Studio) project file
First open your GS project file in Genome Studio. This file should have a .bsc extension and will be accompanied by a data folder.

ADD PICTURE HERE

Modify the columns being viewed to only include data that will be used for clustering. If you want to try using different transformations, be sure to include both the raw and the transformed/normalized data.

Click the export button under the 'Full Data Table' tab to export the data as a tabular .txt file

ADD PICTURE HERE

## 2. Reading in the GS export
Open Rstudio/R and load the PolySNPclust package
(If not already installed, see the [GGcall main page](https://github.com/mtmcgowan/GGcall) for installation instructions)
`library(PolySNPclust)`


Call the processGSexport function to read in the data

`GSdata <- processGSexport(path/to/demo/data/wheat_90k_demo.txt)`

This function has only a single parameter 'exportpath' which is the location of the GS export file. An example export is included in the PolySNPclust repository in the data folder named 'wheat_90k_demo.txt'. This data is from a population of 241 wheat accessions that were tested with the [90k iSelect SNP chip](http://onlinelibrary.wiley.com/doi/10.1111/pbi.12183/abstract). To keep computational time down, only a subset of 3,000 markers is included in the demo data.

The GS export contains a lot of unnecessary variables. The processGSexport function reads only relevant columns and stores them in a list. The object returned is a 2-element list with the first element being a data frame with theta values and the second element containing intensity or R values.

## 3. Clustering the data
The next step is to actually cluster the data. To do this, the R package Rmixmod is automatically used to cluster the 'theta' and 'r' signal variables in the SNP chip data. Because this process is considerably time intensive, clustering is sped up by using parallel processing on multiple cores. After the command is entered, multiple threads are started on each core. As each core finishes clustering a marker, the R terminal will update. This should take roughly an hour if you are using a quad-core machine.

`mixmodout <- cluster.markers(GSdata)` 




