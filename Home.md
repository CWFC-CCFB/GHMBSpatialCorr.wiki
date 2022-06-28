# The GHMBSpatialCorr package for R

## Introduction

The GHMBSpatialCorr package provides functions to calculate the correlations between residual errors in the context of generalized hierarchical model-based inference. All the functionalities are implemented in the Java library SpatialCorrCalc, which is the back-end of this R package. There is a dependence on the J4R package in order to execute Java native code from the SpatialCorrCalc library.

## Requirements

To properly work, the GHMBSpatialCorr package requires that Java 8 (or later) is installed on your computer. Please see the [J4R](https://github.com/CWFC-CCFB/J4R/wiki) webpage for more information. 

## How to install the GHMBSpatialCorr package

Copy these lines in your R console:

~~~R
install.packages("https://sourceforge.net/projects/repiceasource/files/latest/download", repos = NULL,  type="source") ### To install J4R (dependency)
library(remotes)
install_github("CWFC-CCFB/GHMBSpatialCorr") ### install GHMBSpatialCorr directly from GitHub
~~~

The first will install the J4R package. The second makes it possible to use the <code>install_github</code> function. The third one installs the GHMBSpatialCorr package directly from the GitHub repository.

# Version history

Date | Version released | Features and fixed bugs | Comments
---------- | ---------- | ---------- | ---------- | ------ 
2022-06-23 | 0.0.1 | | First stable version 

