# Bayesian adaptive fMRI

Outline
# Introduction
## General background of the problem
## Specific problem to be solved
## Here we ...

# Approach
## [Something to consider: when to introduce a specific psychophysical model vs. to speak in generalities]
## Pipeline overview with a figure
## Setup -- Getting an ROI, having a registration target, defining parameters for QUEST+
## Obtaining a continuously updated time-series from an ROI
## Turning the time-series into outcomes (i.e., beta values that express the response to a trial) 
### Need to deal with the fact that BOLD fMRI signals are relative, only have values defined as difference between conditions
## We have to map continuous BOLD beta values (% signal change) to discrete QUEST+ outcomes (bins)
## Describe the process of updating the QUEST model to get the next trial
### We do not know at the outset the maximum amplitude of the BOLD fMRI response, nor what will be the most effective stimulus at evoking that maximal response.
### Given a finite amount of computing power, we have to represent the QUEST+ output with discrete bins. If we have the maximum amplitude wrong, we could overflow the bins (that would be bad) or the max response might occur at a relatively low point in the bin extent, leading to undesired coarseness in the sampling of the response. i.e., we don't know what the right resolution and range are


# Simulation
# Demonstration
# Discussion