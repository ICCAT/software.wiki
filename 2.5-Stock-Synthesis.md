[Stock Synthesis](https://vlab.noaa.gov/web/stock-synthesis) provides a statistical framework for calibration of a catch-at-age population dynamics model using a diversity of fishery and survey data. It is designed to accommodate both age and size structure in the population and with multiple stock sub-areas. Selectivity can be modeled as age-specific only, size-specific in the observations only, or size-specific with the ability to capture the major effects of size-specific survivorship. The overall model contains subcomponents which simulate the population dynamics of the stock and fisheries, derive the expected values for the various observed data, and quantify the magnitude of difference between observed and expected data.  Some SS features include ageing error, growth estimation, spawner-recruitment relationship, movement between areas, incorporating tagging data, fishery discards, environmental linkages, and time-varying parameters.  SS is most flexible in its ability to utilize a wide diversity of age, size, and aggregate data from fisheries and surveys.  The ADMB C++ software in which SS is written searches for the set of parameter values that maximize the goodness-of-fit, then calculates the variance of these parameters using inverse Hessian and MCMC methods.  A management layer is also included in the model allowing uncertainty in estimated parameters to be propagated to the management quantities, thus facilitating a description of the risk of various possible management scenarios, including forecasts of possible annual catch limits.  The structure of Stock Synthesis allows for building of simple to complex models depending upon the data available.

The most recent version of Stock Synthesis, SS version 3.30.20.

***

**Current Entry** 

**First Entry**	

**First ICCAT Reference** 

**Catalogue Committee**

Proposer:	

Seconder:

Reviewers:

ICCAT Secretariat:

***

### SOFTWARE

[Stock Synthesis](https://vlab.noaa.gov/web/stock-synthesis) (Stock Synthesis is hosted at the NOAA Virtual Lab: All resources are publicly available; no registration is required.)

R package for working with SS models, [r4ss](https://github.com/r4ss/r4ss)

### USER'S GUIDE

[Stock Synthesis User Guide and Installation in Guithub](https://github.com/nmfs-stock-synthesis/stock-synthesis#tools-for-working-with-stock-synthesis)

Methot, R.D. and Wetzel, C.R. (2013). Stock Synthesis: A biological and statistical
framework for fish stock assessment and fishery management. Fisheries Research, 
142: 86-99. https://doi.org/10.1016/j.fishres.2012.10.012