[JABBA](https://github.com/jabbamodel/JABBA) is an open-source modelling software entitled 'Just Another Bayesian Biomass Assessment' (JABBA), under the class of generalized Bayesian State-Space Surplus Production Model. This software has been widely applied in stock assessments of highly migratory species (sharks, tuna, and billfishes) around the world. JABBA presents a unifying, flexible framework for biomass dynamic modelling, runs quickly, and generates reproducible stock status estimates and diagnostic tools. Default JABBA features include: 1) an integrated state-space tool for averaging and automatically fitting multiple catch per unit effort (CPUE) time series; 2) data-weighting through estimation of additional observation variance for individual or grouped CPUE; 3) selection of Fox, Schaefer, or Pella- Tomlinson surplus production functions; 4) options to fix or estimate process and observation variance components; 5) model diagnostic tools; 6) future projections for alternative catch regimes; and 7) a suite of inbuilt graphics illustrating model fit diagnostics and stock status results.

***

**Current Entry** April 2020

**First Entry** April 2019

**First ICCAT Reference** [SCRS/2017/035](https://www.iccat.int/Documents/CVSP/CV074_2017/n_4/CV074041836.pdf)


**Catalogue Committee**

Proposer:	 

Seconder:

Reviewers:

ICCAT Secretariat:

***

### SOFTWARE
JABBA R package `library(JABBA)` is available: <br>

`devtools:: install_github("jabbamodel/JABBA")` <br>

 `library(JABBA)` <br>

[JABBA](https://github.com/jabbamodel/JABBA) contains source codes, documentation, and [tutorial vignette](https://github.com/jabbamodel/JABBA/blob/master/Tutorial_Vignette.md)

### USER'S GUIDE

[Model Execution Vignette](https://github.com/jabbamodel/JABBA/blob/master/Tutorial_Vignette.md)

#### Contact details

Henning Winker  
Joint Research Centre (JRC), European Commission, Ispra, Italy <br>
henning.winker@gmail.com; Henning.WINKER@ec.europa.eu

#### License

JABBA is published as a peer-reviewed open-access publication in the journal [Fisheries Research](https://www.sciencedirect.com/science/article/pii/S0165783618300845).  
JABBA is distributed through the global open-source platform GitHub and is accessible free at https://github.com/JABBAmodel.

#### Diagnostics

JABBA routinely produces a number of JABBA standard model diagnostics: 

+ Plots showing the fits to the observed abundance indices

+ The 'JABBA' residual plot, which displays: (i) colour coded lognormal residuals of observed versus predicted CPUE indices per index, (ii) boxplots indicating the median and quantiles of all residuals available for any given year; the area of each box indicates the strength of the discrepancy between CPUE series (larger box means higher degree of conflicting information), and (iii) a loess smoother through all residuals to assess auto-correlated residual patterns

+ A plot showing the process error deviates on biomass which were calculated by taking the difference between deterministic expectation of log biomass and stochastic realization of the log biomass at each time step

+ Plot displaying of posterior and prior distributions for all estimable parameters, combined with the following two metrics: (i) the posterior to prior mean ratio (PPMR) to assess the direction in which the posteriors are influenced in relation to the prior by the data and (ii) the posterior to prior variance ratio (PPVR) to further assess which parameters are informed by data.

+ Plots showing the MCMC traces of all estimable parameters

+ JABBA outputs summary results for CPUE residuals, RMSE, and DIC in a diagnostic results CSV file.

+ Convergence of the MCMC samples to the posterior distribution is monitored via visual inspection of the trace, and Heidelberger and Welch diagnostic and Geweke's test as implemented in the coda R package. 

Diagnostics for JABBA are also available in the JABBA diagnostics (will work on that one) [vignette](https://github.com/jabbamodel/JABBA/blob/master/Model%20Diagnostics%20Vignette.Rmd)


#### History of method and peer review

JABBA is published as a peer-reviewed open-access publication in the journal [Fisheries Research](https://www.sciencedirect.com/science/article/pii/S0165783618300845). 

JABBA has emerged from the development of a user-friendly R to JAGS interface for fitting generalized Bayesian State-Space Surplus Production Models to generate reproducible stock status estimates and diagnostics for a wide variety of fisheries. 
JABBA has been subsequently tested and refined during several assessments, including: 

+ [ICCAT South Atlantic swordfish (SWO)]( https://www.iccat.int/Documents/Meetings/Docs/2017_ATL_SWO_ASS_REP_ENG.pdf)

+ [ICCAT Atlantic blue marlin (BUM)](https://www.iccat.int/Documents/Meetings/Docs/2018/REPORTS/2018_BUM_SA_ENG.pdf)

+ [ICCAT Atlantic bigeye tuna (BET)](https://www.iccat.int/Documents/Meetings/Docs/2018/REPORTS/2018_BET_SA_ENG.pdf)

+ [IOTC Indian Ocean striped marlin (MLS)](http://www.iotc.org/documents/WPB/16/16-MLS_JABBA)

+ [IOTC Indian Ocean black marlin (BLM)](http://www.iotc.org/documents/WPB/16/15-BLM_JABBA)

+ [NOAA Hawaii Kona crab benchmark assessment (KONA)]( https://www.fisheries.noaa.gov/resource/document/2018-benchmark-stock-assessment-main-hawaiian-islands-kona-crab)


Addtional external reviews involving JABBA were conducted by:

+ Richard Methot: [2017 ICCAT Swordfish Assessment](https://www.iccat.int/Documents/Meetings/Docs/2018/REPORTS/2018_BET_SA_ENG.pdf)

+ Sean Cox, Sarah Gaichas, Malcolm Haddon and AndrÃ© E Punt: [International Review Panel Report for the 2018 International Fisheries Stock Assessment Workshop, 26 -30 November 2018, South Africa](http://webcms.uct.ac.za/sites/default/files/image_tool/images/302/pub/2018/IWS2018/MARAM_IWS_2018_Final_Panel_Report.docx)

+ Rishi Sharma: [Review of IOTC Yellowfin Tuna (YFT) assessment in 2018](http://www.iotc.org/sites/default/files/documents/2018/11/IOTC-2018-SC21-INF02.pdf)

+ Malcom Haddon: [Center for Independent Experts (CIE) Independent Peer Review of the 2018 Benchmark Stock Assessment of the Main Hawaiian Islands Kona Crab Fishery](https://www.st.nmfs.noaa.gov/Assets/Quality-Assurance/documents/peer-review-reports/2018/2018_10_Haddon_Hawaii_Kona_Crab_assessment_review_report.pdf)  




#### Validation by programmer


#### Tests by others


## References
[Winker, H., Carvalho, F., Kapur, M. (2018) JABBA: Just Another Bayesian Biomass Assessment. Fisheries Research 204: 275-288.](https://www.sciencedirect.com/science/article/pii/S0165783618300845)

