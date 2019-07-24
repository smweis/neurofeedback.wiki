This page is a first attempt at synthesizing the methods and challenges for integrating the Quest+ framework with the temporal fitting engine for simulating fMRI data and for fitting multi-parameter psychometric functions. 

# Quest plus

## Background

Quest plus (Q+) is an enhancement of the Quest framework for estimating psychometric functions that allows for multiple parameters (whereas Quest just allowed for the estimation of one parameter). Consider a response function wherein some independent variable (e.g., temporal frequency: the frequency at which a screen oscillates between dark and light) can be fit with a number of (e.g., 3) parameters to a dependent variable (e.g., V1-BOLD, the average amplitude of BOLD signal in visual cortex). 

If the parameters are unknown but can be estimated within some range, then the parameter space (for 3 parameters) to search through is cubic and could be quite large. To discover those parameters, one would typically have to randomly vary temporal frequency, then estimate the best fit of the data. Randomly varying the temporal frequency is non-optimal because a given frequency may selected for which there is already a well-defined value, meaning minimal reductions in uncertainty about the parameter ranges. 

Q+ uses the current set of data to identify the stimulus which could be presented next to produce the greatest reduction in uncertainty about the parameter values. For example, based on the data from trials 1 to 10, Q+ may identify a presentation of 32 Hz flicker as the optimal next stimulus to maximally reduce uncertainty in the parameter values. Then based on data from that trial, Q+ will make a new recommendation. 

## Modifications

Q+ performs its task by first estimating the likelihood of a given response for a given frequency for all possible sets of parameters. Typically, Q+ is used to estimate parameters given a binary behavioral response (although a 3-category response also exists). The initial input to the model may be the probability of a 'yes' response vs. 'no' response for a particular stimulus. Instead, here, we need to categorize the probability of a given BOLD response. The main challenge here is to establish a baseline for the BOLD signal, which is in arbitrary units and varies across runs and individuals. 

To do so, we take advantage of the fact that we are modeling the BOLD signal using a function that has a minimum, the Watson temporal model (The model is expressed in Eq 45 of Watson, A.B. (1986). Temporal sensitivity. In Handbook of Perception and Human Performance, Volume 1, K. Boff, L. Kaufman and J. Thomas, eds. (New York: Wiley), pp. 6-1-6-43). First, we ensure some estimate of the baseline BOLD signal, operationalized as the BOLD response to the baseline frequency (0 Hz). That baseline BOLD signal is set to zero and all other responses are measured with respect to the baseline (reference coding). 

Q+ also requires a categorical output, but the BOLD signal is continuous. So, in addition to estimating a baseline, we also estimate what the max BOLD signal is. We do this by using the Watson temporal model and Q+'s current best guess at what the parameters are to fit a model to the BOLD data and use the maximum BOLD value for that model as the best guess for what the maximum BOLD should be. 

Due to this estimation of the max BOLD signal on each trial, we must recalculate for each preceding trial which bin the BOLD value fell in. 

For example, say that data from the 4th trial changed the parameter estimates, and therefore the estimated maximum BOLD value changed from 2.1 to 4.2. Let's also say that the preceding 3 trials yielded BOLD values of 0.8, 1.1, 1.4, and 0.2 (all relative to the 0 baseline trial). If we had 21 outcome categories, then those trials would have had outcomes values of 8, 11, 14, and 2. But, with the new max BOLD, they would change to 16, 22, 28, and 4. 

# The Temporal Fitting Engine 
