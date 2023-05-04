# The GHMBSpatialCorr package for R

## Introduction

The GHMBSpatialCorr package provides functions to calculate the correlations between residual errors in the context of generalized hierarchical model-based inference. All the functionalities are implemented in the Java library SpatialCorrCalc, which is the back-end of this R package. There is a dependence on the J4R package in order to execute Java native code from the SpatialCorrCalc library.

In the current version, the package only handles exponential spatial correlation structures:

![f1]

where ![f2] is the correlation, ![f3] is the Euclidean distance between population units ![f4] and ![f5], and ![f6] is a parameter to be estimated.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\rho=e^{-d_{ii'}/\theta}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\rho
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=d_{ii'}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=i
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=i'
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\theta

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

## How it works

Here is an example of code:

~~~R
require(GHMBSpatialCorr)
data("popExample") ### the population
data("FIDs1") ### the id of the population units in sample s1
data("FIDs2") ### the id of the population units in sample s2

corrCalc <- SpatialCorrelationCalculator(30, 0.001) ### 30x30 m resolution, 0.001: distances are in km

initializeCalculator(corrCalc, popExample$FID, popExample$UTM_X, popExample$UTM_Y, FIDs1, FIDs2) ### initialize the calculator

theta <- 0.5

matOmegaSum <- getCorrelationSumForResidualErrors(corrCalc, theta)  ### return the product of 1_N^T x Omega x 1_N (see Eq. 5 in the manuscript)

matxD1 <- getCorrelationSumsForTheseUnits(corrCalc, theta, sample = 1) ### returns the product D x 1_N (see Eq. 5 in the manuscript)

shutdownClient()### shutdown the Java server
~~~




# Version history

Date | Version released | Features and fixed bugs | Comments
---------- | ---------- | ---------- | ---------- 
2022-06-28 | 0.0.1 | | First stable version 
2023-05-03 | 1.0.0 | | Implementation of continuous integration. The package now meets the CRAN standards.

