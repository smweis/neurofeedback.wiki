# Bayesian adaptive fMRI

Outline
# Introduction
## General background of the problem

## Specific problem to be solved

## Here we ...


# Approach
## [Something to consider: when to introduce a specific psychophysical model vs. to speak in generalities]

![](https://raw.githubusercontent.com/smweis/smweis.github.io/master/files/Methods_Figure.png)
Figure 1. An overview of the processing pipeline in converting a BOLD signal to a Quest+ outcome. An ROI is extracted during each TR as a human subject undergoes functional MRI (A) then averaged (black dots, B) and concatenated with previously collected TRs and modeled with the temporal fitting engine (TFE, red line, B). The TFE returns beta weights for each trial (blue lines, B). The TFE also models baseline trials together and rescales all BOLD values so that the baseline beta weight is 0. Each beta weight is then assigned a bin between 1 and 21 (although the number of bins is a parameter chosen by the experimenter). Bin size is determined by the estimation of a maximum BOLD value, which is initialized by the experimenter then estimated by Quest+. Bin numbers and stimulus frequency are then fed into Quest+........

In these experiments, we will model a simple experiment in which a human subject views a flickering checkerboard at various temporal frequencies while undergoing functional MRI scanning. Various models have been proposed that can predict the response of primary visual cortex (V1) as a function of (log) temporal frequency. These include the Watson temporal model [CITE], the difference of exponentials [CITE], and the Naka-Rushton model [CITE]. Each of these models has multiple parameters, meaning the possible parameter space to explore while fitting models is intractable, thus making them difficult to fit without a large amount of data. 

Quest+, a Bayesian implementation of a staircase procedure, can potentially give traction on this issue. As an experiment proceeds, Quest+ can control which stimulus frequency to present next on the basis of previously observed frequency-V1 response pairings. Because Q+ can choose the stimulus frequency that will potentially improve model fit the greatest, this may result in less data to converge on a good model solution. 

Our general approach is to integrate the temporal fitting engine (TFE) to model the continuous BOLD signal and extract beta values, with Quest+ to update psychophysical model parameters on the basis of expected stimulus-response pairings. Using closed-loop real-time fMRI, we can model the BOLD signal on the fly with the TFE and feed this output to Q+ to suggest the next trial. 

Before implementing this approach with closed-loop real-time fMRI, we must address several challenges of varying difficulty. 

## Challenge 1: Turning the time-series into betas (i.e., beta values that express the response to a trial) 

Constraining ourselves to a single ROI - primary visual cortex (V1), the output from a BOLD fMRI experiment is a timeseries. For simplicity, we average over the signal in V1 for every BOLD image (i.e., each TR). The first challenge to overcome is turning this timeseries into a series of beta weights, each of which corresponds to the signal in V1 in response to a stimulus. In order to know the response of a set of voxels in response to a stimulus, the hemodynamic response function must be modeled and beta weights extracted. The TFE has built-in tools to solve these problems. 

### Describe here the TFE

[Geoff]? 

## Challenge 2: BOLD signals are relative

BOLD fMRI signals are relative, meaning there is no way to know what a minimum response to a trial might be. To handle this in the current experiment, we inserted 0hz frequency trials at the beginning of each run and every [6] trials. Each time a new baseline trial occurs, the TFE models all existing baseline trials together then re-scales all beta weights using the baseline trial as zero. 


## Challenge 3: BOLD signals are continuous but Quest+ requires discrete outcomes.



### Describe how we model the noisiness (sd) of the response as a Gaussian distribution of responses across bins.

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

## Pipeline overview with a figure



## MRI / realtime setup -- Need anatomy from subject, get an ROI, having a registration target

## Going from raw DICOMS to time-series from an ROI



### Motion correction?



### Output: a file that contains a continuously updated time series derived from an ROI

## Cleaning up a continuously updated time-series
### Correction for linear drift? Other kinds of confounds prior to analysis? Mean centering.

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