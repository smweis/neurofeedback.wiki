# Bayesian adaptive fMRI

Outline
# Introduction
## General background of the problem

## Specific problem to be solved

## Here we ...


# Approach
## [Something to consider: when to introduce a specific psychophysical model vs. to speak in generalities]

## Pipeline overview with a figure

## MRI / realtime setup -- Need anatomy from subject, get an ROI, having a registration target

## Going from raw DICOMS to time-series from an ROI

### Motion correction?
### Output: a file that contains a continuously updated time series derived from an ROI

## Cleaning up a continuously updated time-series
### Correction for linear drift? Other kinds of confounds prior to analysis? Mean centering.

## Turning the time-series into betas (i.e., beta values that express the response to a trial) 
### Describe here the TFE
### Need to deal with the fact that BOLD fMRI signals are relative, only have values defined as difference between conditions

## We have to map continuous BOLD beta values (% signal change) to discrete QUEST+ outcomes (bins)

## Describe how we model the noisiness (sd) of the response as a Gaussian distribution of responses across bins.

## Describe the process of updating the QUEST model to get the next trial
### We do not know at the outset the maximum amplitude of the BOLD fMRI response, nor what will be the most effective stimulus at evoking that maximal response.
### Given a finite amount of computing power, we have to represent the QUEST+ output with discrete bins. If we have the maximum amplitude wrong, we could overflow the bins (that would be bad) or the max response might occur at a relatively low point in the bin extent, leading to undesired coarseness in the sampling of the response. i.e., we don't know what the right resolution and range are

## How to handle carrying a trained QUEST model from one acquisition to the next.

## A big challenge: The geometric increase in the size of the sampled parameter space and the resulting memory and computational requirements. That is, the parameters of the modeled response must also be represented in discrete units. This can be problematic if the parameters are not well known in advance.

# Simulation
## Describe a forward model simulation which includes autocorrelated noise and the HRF response

## Show an example simulated experiment with the convergence of the adaptive procedure upon the parameter(s) of the response function

## Explore choices for the trial duration and TR to find optimal experimental design for rapid and accurate parameter characterization. Examples: How finely to sample the stimulus space; scan length, number of trials, stimulus duration; Forcing occasional "baseline" trials to account for 1/f drift in the BOLD fMRI signal

## Comparison of method of constant stimuli to Bayesian adaptive fMRI for time to achieve a given degree of confidence in an experimental parameter.

## Computation time on typical hardware

# Demonstration

## Describe approach for the demonstration (e.g., scan parameters, Multi-band or not), the screen, the stimuli.

## Datasets collected under QUEST+ and traditional method of constant stimulus procedures
### QUEST+ output will tell us the confidence in the parameter estimate as a function of time.
### Analyze the Constant stimuli data with progressively longer amounts of the data to determine parameter estimate confidence as a function of scan time

# Discussion

## Limitations
### This is really only useful if you already have a strong prior on the possible shape of the response function.
### A great use case is when the distribution and/or bounds on the parameter values for a population is known, but the investigator now wishes to estimate the parameter value for a particular individual under study.

## Extensions
### Model parameters that account for variation across cortical space. Could have a model that takes as input multiple time-series and then has a parameter that describes systematic variation in responses across space (e.g., retinotopic mapping).
### Could model not just parameters for the neural response, but physiologic parameters as well. E.g., the parameters that define the shape of the hemodynamic response, or saturating non-linearities in the conversion of neural activity to BOLD signal.