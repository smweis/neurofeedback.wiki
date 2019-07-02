This page is a first attempt at synthesizing the methods and challenges for integrating the Quest+ framework with the temporal fitting engine for simulating fMRI data and for fitting multi-parameter psychometric functions. 

# Q+

## Background

Quest plus (Q+) is an enhancement of the Quest framework for estimating psychometric functions that allows for multiple parameters (whereas Quest just allowed for the estimation of one parameter). Consider a response function wherein some independent variable (e.g., temporal frequency: the frequency at which a screen oscillates between dark and light) can be fit with a number of (e.g., 3) parameters to a dependent variable (e.g., V1-BOLD, the average amplitude of BOLD signal in visual cortex). 

If the parameters are unknown but can be estimated within some range, then the parameter space to search through is cubic and could be quite large. To discover those parameters, one would typically have to randomly vary temporal frequency, then estimate the best fit of the data. 

Q+ will use the data from each trial to calculate which temporal frequency will lead to the greatest reduction in uncertainty about the parameter values. In other words, based on the data from trial 1, Q+ may identify 32 Hz as the temporal frequency that will reduce uncertainty about the parameter values the most. Then based on data from that trial, Q+ will make a new recommendation. 

## Modifications

Q+ performs its task by estimating the uncertainty for all possible sets of parameters, presuming 

